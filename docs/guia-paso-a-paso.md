# Guía paso a paso: autenticación centralizada con RADIUS

Windows Server (Active Directory y NPS), FreeIPA con FreeRADIUS en Rocky Linux y MikroTik CHR, todo en VirtualBox.

El router MikroTik autentica a los usuarios contra un servidor Windows (NPS y Active Directory) y, si ese servidor no responde, contra un Linux (FreeIPA y FreeRADIUS). Además aplica límites de velocidad según el grupo del usuario.

## 0. Máquinas, redes y claves

| VM | Sistema | Rol | IP |
|----|---------|-----|----|
| DC01 | Windows Server | Active Directory, DNS y NPS | 192.168.226.10 |
| ipa | Rocky Linux 9 | FreeIPA y FreeRADIUS | 192.168.226.20 |
| CHR01 | MikroTik CHR | Router, DHCP, NAT y servidor PPPoE | 192.168.226.254 |
| Cliente | Windows 11 | Prueba de conexión PPPoE | DHCP |

**Descargas**

- Rocky Linux 9, arquitectura x86_64, ISO Minimal (rockylinux.org/download). Verifica el checksum.
- Windows Server: imagen de evaluación del Microsoft Evaluation Center.
- MikroTik CHR: imagen VDI de mikrotik.com/download/chr (canal Stable). Es un ZIP: extráelo antes de usarlo.

**Redes en VirtualBox**

- DC01, ipa y el cliente: un adaptador en Red interna con el nombre `intnet`.
- CHR01: adaptador 1 en NAT (será `ether1`, sale a internet) y adaptador 2 en Red interna `intnet` (será `ether2`, la LAN).

**Orden de armado:** Windows, NPS, FreeIPA (con internet por NAT), MikroTik, FreeRADIUS y cliente. Cuando el CHR está configurado, todas las VMs salen a internet a través de él (gateway 192.168.226.254).

**Claves.** Define las tuyas y guárdalas fuera del repositorio. En la guía aparecen como marcadores:

- `<CLAVE_DSRM>`: modo de restauración de Active Directory.
- `<CLAVE_ALUMNO>` y `<CLAVE_ADMIN_USER>`: usuarios `alumno1` y `admin` de Active Directory.
- `<CLAVE_ALUMNO2>`: usuario `alumno2` de FreeIPA.
- `<CLAVE_DM>`: Directory Manager de FreeIPA (el superusuario de LDAP).
- `<CLAVE_IPA_ADMIN>`: usuario `admin` de FreeIPA.
- `<SECRETO_RADIUS>`: secreto compartido, idéntico en NPS, MikroTik y FreeRADIUS.

Una clave de usuario de Active Directory no puede contener el nombre de ese usuario: por eso fallaba una clave como Alumno123 para alumno1.

**Plantilla de red para las VMs Linux**

```
nmcli connection show
sudo nmcli connection modify <CONEXION> ipv4.method manual ipv4.addresses 192.168.226.X/24 ipv4.gateway 192.168.226.254 ipv4.dns 8.8.8.8
sudo nmcli connection down <CONEXION>
sudo nmcli connection up <CONEXION>
ip a
```

Reemplaza `<CONEXION>` por el nombre de la conexión (por ejemplo `enp0s3`).

## 1. Windows Server: controlador de dominio (DC01)

Todo en PowerShell como administrador.

**1.1 Nombre del equipo.** El servidor se reinicia solo:

```
Rename-Computer -NewName 'DC01' -Restart
```

**1.2 IP fija.** Por la interfaz (Configuración, Red, Ethernet, Editar IP, Manual) o por PowerShell. Comprueba el nombre real del adaptador con `Get-NetAdapter`:

```
Get-NetAdapter
New-NetIPAddress -InterfaceAlias 'Ethernet' -IPAddress 192.168.226.10 -PrefixLength 24 -DefaultGateway 192.168.226.254
Set-DnsClientServerAddress -InterfaceAlias 'Ethernet' -ServerAddresses 127.0.0.1
```

El gateway todavía no responde porque el router se configura más adelante. Es normal.

**1.3 Active Directory y el dominio lab.local.** El servidor se reinicia al terminar:

```
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName 'lab.local' -InstallDns -SafeModeAdministratorPassword (ConvertTo-SecureString '<CLAVE_DSRM>' -AsPlainText -Force) -Force
```

Las advertencias sobre la delegación DNS y la IP estática de IPv6 son normales en un laboratorio.

**1.4 Verificar** el dominio y el servicio DNS:

```
Get-ADDomain
Get-Service dns
```

**1.5 Grupos y usuarios.** Las claves no pueden contener el nombre del usuario:

```
New-ADGroup -Name 'Internet-Users' -GroupScope Global
New-ADGroup -Name 'Internet-Admins' -GroupScope Global
New-ADUser -Name 'alumno1' -UserPrincipalName 'alumno1@lab.local' -AccountPassword (ConvertTo-SecureString '<CLAVE_ALUMNO>' -AsPlainText -Force) -Enabled $true
New-ADUser -Name 'admin' -UserPrincipalName 'admin@lab.local' -AccountPassword (ConvertTo-SecureString '<CLAVE_ADMIN_USER>' -AsPlainText -Force) -Enabled $true
Add-ADGroupMember -Identity 'Internet-Users' -Members 'alumno1'
Add-ADGroupMember -Identity 'Internet-Admins' -Members 'admin'
```

**1.6 Comprobar.** Abre `dsa.msc` (Win+R) y revisa que los usuarios existan y estén habilitados, o usa:

```
Get-ADGroupMember -Identity 'Internet-Users'
Get-ADGroupMember -Identity 'Internet-Admins'
```

Opcional, para que el DC resuelva nombres de internet: `Add-DnsServerForwarder -IPAddress 8.8.8.8`.

## 2. NPS en DC01: autenticar y autorizar

Instala el rol y abre la consola (`nps.msc`):

```
Install-WindowsFeature NPAS -IncludeManagementTools
```

**2.1 Cliente RADIUS (el router).** En RADIUS Clients and Servers, clic derecho en RADIUS Clients, New:

- Friendly name: `MikroTik-CHR`
- Address: `192.168.226.254` (revisa que no tenga un número mal escrito)
- Shared secret: Manual, con `<SECRETO_RADIUS>` en los dos campos. Debe ser idéntico al del MikroTik.

**2.2 Política para usuarios (10 Mbps).** En Policies, clic derecho en Network Policies, New:

1. Policy name: `Internet 10Mbps`. Type of network access server: Unspecified.
2. Conditions: Add, User Groups, Add Groups, escribe `Internet-Users`, Check Names y OK.
3. Access permission: Access granted.
4. Authentication methods: deja marcados solo MS-CHAP-v2 y MS-CHAP, sin EAP.
5. Constraints: sin cambios.
6. Settings, RADIUS Attributes, Vendor Specific, Add. En Vendor elige Custom, selecciona Vendor-Specific y pulsa Add dos veces.
7. Enter Vendor Code: `14988` (MikroTik). Marca Yes, it conforms y pulsa Configure Attribute.
8. Vendor-assigned attribute number: `8` (es Mikrotik-Rate-Limit). Attribute format: String. Attribute value: `10M/10M`.
9. Next y Finish.

El valor lleva solo el límite (`10M/10M`), sin el nombre del atributo. Escribirlo con el texto `Mikrotik-Rate-Limit=` adentro es un error.

**2.3 Política para administradores (100 Mbps).** Repite el proceso con el nombre `Internet 100Mbps`, el grupo `Internet-Admins` y el valor `100M/100M`. Revisa que las dos políticas queden por encima de las políticas por defecto de Windows en Processing Order.

**2.4 Registrar NPS en Active Directory y revisar el firewall.** En `nps.msc`, clic derecho en NPS (Local), Register server in Active Directory y acepta. Sin ese registro, NPS no puede leer las cuentas del dominio y rechaza a los usuarios. La instalación del rol suele abrir los puertos UDP 1812 y 1813. Compruébalo con:

```
Get-NetFirewallRule -DisplayName '*Network Policy Server*' | Select-Object DisplayName, Enabled
```

## 3. FreeIPA en Rocky Linux (ipa)

**3.1 Instalar los paquetes con internet.** Deja el adaptador de la VM en NAT por ahora. Instalar FreeRADIUS en este momento te ahorra volver a salir a internet más adelante:

```
sudo dnf -y update
sudo dnf install -y freeipa-server freeipa-server-dns freeradius freeradius-ldap freeradius-utils
```

**3.2 Pasar la VM a la red interna.** Apágala, cambia el adaptador 1 a Red interna (`intnet`), enciéndela y aplica la plantilla de red del paso 0 con la IP `192.168.226.20/24`.

**3.3 Nombre y archivo hosts.** FreeIPA exige un nombre completo que resuelva a la IP del servidor:

```
sudo hostnamectl set-hostname ipa.lab.local
echo '192.168.226.20 ipa.lab.local ipa' | sudo tee -a /etc/hosts
```

**3.4 Instalar y promover el servidor.** Tarda varios minutos. Escríbelo en una sola línea:

```
sudo ipa-server-install --unattended --realm=LAB.LOCAL --domain=lab.local --hostname=ipa.lab.local --ip-address=192.168.226.20 --setup-dns --no-forwarders --ds-password='<CLAVE_DM>' --admin-password='<CLAVE_IPA_ADMIN>'
```

`<CLAVE_DM>` y `<CLAVE_IPA_ADMIN>` son claves que defines tú. Si al copiar el comando se rompe algún guion, escribe `--no-forwarders` a mano.


**3.5 Abrir el firewall:**

```
for s in freeipa-ldap freeipa-ldaps dns http https kerberos kpasswd ntp; do sudo firewall-cmd --permanent --add-service=$s; done
sudo firewall-cmd --reload
```

**3.6 Salida a internet** (cuando el CHR esté listo, paso 4). FreeIPA instaló su propio DNS, así que conviene agregarle un reenviador:

```
kinit admin
ipa dnsconfig-mod --forwarder=8.8.8.8
```

**3.7 Usuario de prueba y hashes:**

```
kinit admin
ipa user-add alumno2 --first=Alumno --last=Dos --password
kinit alumno2
```

La clave que fija el administrador queda expirada, y `kinit alumno2` te obliga a cambiarla. Ese cambio activa la cuenta y genera los hashes Kerberos y NT (`ipaNTHash`) que FreeRADIUS necesita más adelante.

**3.8 Comprobar que el hash existe** (te pedirá `<CLAVE_DM>`):

```
ldapsearch -x -D 'cn=Directory Manager' -W -b 'cn=users,cn=accounts,dc=lab,dc=local' uid=alumno2 ipaNTHash
```

Si no aparece el atributo `ipaNTHash`, cambia la clave del usuario de nuevo y, si sigue sin aparecer, revisa en la documentación de FreeIPA el soporte de NT hash.

## 4. MikroTik CHR (CHR01)

**4.1 Crear la VM.** Crea una VM de tipo Linux, versión Other Linux (64-bit), con 1 GB de RAM, usando como disco existente el `.vdi` extraído. Adaptador 1 en NAT (será `ether1`) y adaptador 2 en Red interna `intnet` (será `ether2`). Entra con el usuario `admin` y sin clave: te pedirá definir una.

El CHR arranca con una licencia gratuita, que limita la velocidad. No afecta a la autenticación ni a la cola de 10M/10M, pero sí a una prueba de velocidad real. Consulta la documentación de licencias de MikroTik si necesitas medirla.

**4.2 Red, DHCP y salida a internet.** Pega estos comandos en la terminal del router:

```
/system identity set name=CHR01
/interface bridge add name=bridge-lan
/interface bridge port add bridge=bridge-lan interface=ether2
/ip address add address=192.168.226.254/24 interface=bridge-lan
/ip dhcp-client add interface=ether1 disabled=no
/ip pool add name=pool-lan ranges=192.168.226.100-192.168.226.200
/ip pool add name=pool-pppoe ranges=192.168.227.10-192.168.227.254
/ip dhcp-server add name=dhcp-lan interface=bridge-lan address-pool=pool-lan authoritative=yes
/ip dhcp-server network add address=192.168.226.0/24 gateway=192.168.226.254 dns-server=192.168.226.10
/ip dhcp-server enable [find name=dhcp-lan]
/ip firewall nat add chain=srcnat out-interface=ether1 action=masquerade
```

Si `ether1` ya tenía un cliente DHCP por defecto, el comando de `dhcp-client` avisará que ya existe: ignóralo. Comprueba la salida a internet con `/ping 8.8.8.8`.

**4.3 Autenticación por RADIUS, perfiles y servidor PPPoE:**

```
/ppp aaa set use-radius=yes accounting=yes interim-update=1m
/radius add address=192.168.226.10 secret=<SECRETO_RADIUS> service=ppp timeout=5s
/radius add address=192.168.226.20 secret=<SECRETO_RADIUS> service=ppp
/ppp profile add name=10Mbps rate-limit=10M/10M
/ppp profile add name=100Mbps rate-limit=100M/100M
/ppp profile set [find name=default] remote-address=pool-pppoe local-address=192.168.226.254
/interface pppoe-server server add interface=bridge-lan service-name=Internet authentication=mschap2 default-profile=default
/interface pppoe-server server print
```

Si el servidor PPPoE aparece deshabilitado (con la marca X), actívalo con `/interface pppoe-server server enable 0`.

**Cómo funciona el failover.** El orden de las entradas de `/radius` es la prioridad. El router pregunta primero a 192.168.226.10 (NPS) y solo pasa a 192.168.226.20 (FreeRADIUS) si el primero no responde en 5 segundos. Si NPS responde Access-Reject, el router no consulta al segundo. El límite de velocidad que envía RADIUS pisa el del perfil.

**4.4 Registro de RADIUS para diagnosticar:**

```
/system logging add topics=radius,debug
/log print where topics~"radius"
```

## 5. FreeRADIUS en ipa: el servidor de respaldo

FreeRADIUS ya quedó instalado en el paso 3. Se usa el FreeRADIUS estándar y no el módulo integrado de FreeIPA, para evitar problemas de dependencias.

**5.1 Certificados de prueba.** Son obligatorios para que arranque el módulo EAP. El comando tarda unos minutos porque genera parámetros Diffie-Hellman:

```
cd /etc/raddb/certs
sudo ./bootstrap
```

**5.2 Activar el módulo LDAP:**

```
sudo ln -s /etc/raddb/mods-available/ldap /etc/raddb/mods-enabled/ldap
sudo nano /etc/raddb/mods-enabled/ldap
```

Dentro del bloque `ldap { ... }` deja estos valores y descomenta o agrega la línea de `control:NT-Password` dentro de `update { ... }`:

```
server = 'localhost'
port = 389
identity = 'cn=Directory Manager'
password = '<CLAVE_DM>'
base_dn = 'cn=users,cn=accounts,dc=lab,dc=local'

update {
    control:NT-Password := 'ipaNTHash'
}
```

Esa línea le dice al módulo que tome el atributo `ipaNTHash` de FreeIPA y lo use como `NT-Password`, que es lo que necesita MS-CHAPv2 para verificar la respuesta del cliente sin recibir la clave en texto plano. Se usa la cuenta Directory Manager porque lee todos los atributos; en un entorno real conviene una cuenta de servicio de solo lectura.

**5.3 Flujo de peticiones.** Edita `/etc/raddb/sites-enabled/default`:

- En la sección `authorize`, descomenta `ldap` y comprueba que `mschap` esté activo.
- En la sección `authenticate`, descomenta el bloque `Auth-Type LDAP { ldap }`.

**5.4 Autorizar al router.** Agrega al final de `/etc/raddb/clients.conf`:

```
client mikrotik {
    ipaddr = 192.168.226.254
    secret = <SECRETO_RADIUS>
    shortname = mikrotik
}
```

**5.5 Firewall, comprobación y servicio:**

```
sudo firewall-cmd --permanent --add-port=1812/udp --add-port=1813/udp
sudo firewall-cmd --reload
sudo radiusd -C
sudo systemctl enable --now radiusd
sudo systemctl status radiusd
```

Si `radiusd` no arranca, ejecútalo en primer plano con `sudo radiusd -X` y lee el error. Las causas habituales son el módulo `freeradius-ldap` sin instalar o los certificados sin generar.

**5.6 Prueba local con MS-CHAPv2.** El cliente `localhost` ya existe con el secreto `testing123`:

```
radtest -t mschap alumno2 '<CLAVE_ALUMNO2>' localhost 0 testing123
```

Tienes que ver `Access-Accept`. Si sale `Access-Reject`, deja `sudo radiusd -X` corriendo en otra terminal y repite la prueba para ver en qué paso falla.

## 6. Cliente Windows 11, pruebas y failover

**6.1 Conectar el cliente por PPPoE.** El cliente va en la red interna `intnet`. En Windows 11: Configuración, Red e internet, Dial-up, Configurar una nueva conexión, Conectarse a Internet, Banda ancha (PPPoE). Usuario `alumno1@lab.local`, la clave que definiste, nombre de la conexión `Internet`, y Conectar.

**6.2 Verificar el acceso y el límite de velocidad:**

```
ping 8.8.8.8
```

Y en el router:

```
/ppp active print
/queue simple print
```

Debe aparecer una cola dinámica `<pppoe-alumno1@lab.local>` con `max-limit` de 10M/10M, enviada por NPS. Cierra la conexión y repite con `admin@lab.local`: la cola debe mostrar 100M/100M.

**6.3 Probar el failover.** El usuario `alumno2` existe solo en FreeIPA:

1. Con DC01 encendido, intenta conectar con `alumno2`. Se rechaza: NPS responde Access-Reject y el router no consulta al segundo servidor. Es el comportamiento esperado.
2. Apaga DC01 (o detén el servicio con `Stop-Service ias`).
3. Conecta de nuevo con el usuario `alumno2` (sin `@lab.local`). Tras unos 5 segundos de espera, el router consulta a FreeRADIUS en 192.168.226.20 y la conexión se acepta.
4. Comprueba el recorrido en el router (`/log print where topics~"radius"`) y en ipa con `sudo radiusd -X` en otra terminal.

Anota la hora de la caída y la del acceso aceptado: es parte de la documentación.

**6.4 Límite de velocidad para los usuarios de FreeIPA (opcional).** FreeRADIUS no envía límite, así que `alumno2` queda con el perfil por defecto. Para darle 10M/10M, agrega al archivo `/etc/raddb/mods-config/files/authorize` y reinicia `radiusd`:

```
DEFAULT
    Mikrotik-Rate-Limit = "10M/10M"
```

**6.5 Usuario local de emergencia (opcional).** Si ambos servidores RADIUS fallan, el router puede autenticar con un usuario local:

```
/ppp secret add name=fallback password=<CLAVE_FALLBACK> profile=10Mbps
```

Usa una clave real: una cuenta local con clave trivial es un riesgo.

## 7. Diagnóstico: el cliente muestra el error 628

El error 628 ("el equipo remoto terminó la conexión antes de que pudiera completarse") significa que el servidor PPPoE cortó la conexión, casi siempre porque la autenticación falló. Sigue este orden.

**7.1 Qué dice el router**

```
/system logging add topics=pppoe,ppp,radius,debug
/log print follow
/radius monitor 0
```

Interpreta los contadores de `/radius monitor`:

- **Timeouts y reenvíos altos, sin accepts ni rejects:** el router no recibe una respuesta válida de ese servidor. Revisa la red, el firewall, la IP del cliente en NPS y el secreto.
- **Bad replies:** el router recibió respuestas pero las descartó. Es la señal típica de un **secreto compartido distinto** entre el router y NPS.
- **Rejects:** el servidor contesta y rechaza. Mira el motivo en el evento 6273 de DC01.

Si el log muestra un `Access-Reject` que viene de 192.168.226.20, significa que el router ya pasó al servidor secundario (el primero no respondió), y FreeRADIUS rechaza al usuario si este existe solo en Active Directory. Es el comportamiento esperado: el problema real está en el primer servidor.

**7.2 Qué dice DC01.** Activa la auditoría y revisa los eventos en el Visor de eventos, Seguridad:

```
auditpol /set /subcategory:"Network Policy Server" /success:enable /failure:enable
```

Busca los eventos 6272 (concedido), 6273 (denegado, con su Reason Code) y 6274 (solicitud descartada).

**7.3 Causas más probables**

- **El secreto compartido no coincide.** Reescríbelo en los dos lados, idéntico: `/radius set 0 secret=<SECRETO_RADIUS>` en el router y, en NPS, RADIUS Clients, MikroTik-CHR, Propiedades. Confirma antes con `/radius print` que el elemento 0 sea `192.168.226.10`.
- **La IP del cliente en NPS tiene un error de tipeo.** Debe ser exactamente `192.168.226.254`.
- **NPS sin registrar en Active Directory** (paso 2.4).
- **El usuario o la política no coinciden:** usa `alumno1@lab.local`, comprueba que esté en `Internet-Users`, que la política tenga orden de procesamiento correcto y permita MS-CHAP-v2.
- **Firewall de DC01 o servicio detenido.** Comprueba que NPS corra y escuche en el puerto:

```
Get-Service ias
Get-NetUDPEndpoint -LocalPort 1812
```

**7.4 El ping a DC01 falla.** Windows Server bloquea el ping por defecto, así que un ping fallido no prueba que no haya conectividad. Verifica la conectividad real con el sniffer del router mientras intentas conectar:

```
/ip arp print
/tool sniffer quick ip-address=192.168.226.10 ip-protocol=udp port=1812
```

Si quieres usar ping para diagnosticar, permite el ICMP en DC01:

```
New-NetFirewallRule -DisplayName 'Permitir ping' -Protocol ICMPv4 -IcmpType 8 -Direction Inbound -Action Allow
```

Si no hay conectividad de capa 2 (no aparece el .10 en la tabla ARP), revisa en VirtualBox que DC01 y el adaptador 2 del CHR estén en Red interna con exactamente el mismo nombre (`intnet`) y con el cable conectado.

**7.5 Prueba de aislamiento.** Para saber si el problema está en RADIUS, desactívalo un momento y prueba con un usuario local:

```
/ppp aaa set use-radius=no
/ppp secret add name=prueba password=<CLAVE_PRUEBA> service=pppoe profile=default
```

Si conecta con `prueba`, el PPPoE está bien y el problema está en RADIUS o NPS. Después, vuelve a dejarlo como estaba:

```
/ppp aaa set use-radius=yes
/ppp secret remove [find name=prueba]
```

## 8. Problemas frecuentes y mejoras

- **`New-ADUser` falla por complejidad de clave:** la clave contiene el nombre del usuario, o no cumple longitud y complejidad. Usa otra que no incluya el nombre.
- **El router no usa RADIUS:** revisa `/ppp aaa print` (`use-radius=yes`), que el secreto sea idéntico en NPS, MikroTik y FreeRADIUS, y el registro con `/log print where topics~"radius"`.
- **El cliente no conecta por PPPoE:** comprueba con `/interface pppoe-server server print` que el servicio esté habilitado en `bridge-lan` y que el cliente esté en la red interna.
- **El límite de velocidad no se aplica:** revisa el atributo (fabricante 14988, número 8, texto `10M/10M`) y que la política del grupo correcto esté arriba en Processing Order.
- **FreeRADIUS responde Access-Reject:** el usuario no tiene `ipaNTHash` (cambia su clave con `kinit`), el `identity` o la clave del LDAP son incorrectos, o falta el bloque `Auth-Type`. Usa `sudo radiusd -X`.
- **`radiusd` no arranca:** falta `freeradius-ldap` o los certificados de `./bootstrap`.

**Mejoras posibles**

- Usar una cuenta de servicio de solo lectura en el LDAP en vez de Directory Manager.
- Reemplazar MS-CHAPv2, que hoy se considera débil, por EAP-TLS o PEAP con certificados reales en lugar de los de prueba.
- Separar los dominios de Active Directory y FreeIPA.
- Agregar una IP virtual con Keepalived y dos servidores RADIUS iguales.
- Centralizar los registros con Syslog y Graylog, y sumar MFA.
