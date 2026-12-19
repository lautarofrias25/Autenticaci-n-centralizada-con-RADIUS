# Autenticación centralizada y redundante con RADIUS: MikroTik, Windows Server y FreeIPA

Laboratorio de la materia Gestión y seguridad en redes (UTN FRLP), realizado en equipo. Implementa un sistema AAA (autenticación, autorización y contabilidad) donde un router MikroTik delega el control de acceso en dos servidores de identidad independientes, con failover automático.

## Problema y objetivo

Si los usuarios se guardan en cada router, agregar usuarios o cambiar permisos (por ejemplo, límites de velocidad) obliga a configurar cada equipo a mano. Además, depender de un único servidor de autenticación crea un punto único de falla: si cae, nadie accede a la red.

**Objetivo:** centralizar la identidad, aplicar límites de velocidad según el grupo del usuario y mantener el acceso aunque el servidor principal falle.

## Arquitectura

```mermaid
flowchart LR
  C["Cliente Windows 11<br/>conexión PPPoE"] --> R["MikroTik CHR<br/>NAS y servidor PPPoE"]
  R -->|"RADIUS (primero)"| N["DC01<br/>Active Directory + NPS"]
  R -.->|"RADIUS (si hay timeout)"| F["ipa<br/>FreeRADIUS + FreeIPA"]
```

| VM | Sistema | Rol | IP |
|----|---------|-----|----|
| DC01 | Windows Server | Active Directory, DNS y NPS (servidor principal) | 192.168.226.10 |
| ipa | Rocky Linux 9 | FreeIPA (LDAP y Kerberos) y FreeRADIUS (respaldo) | 192.168.226.20 |
| CHR01 | MikroTik CHR | Router, DHCP, NAT, servidor PPPoE y cliente RADIUS | 192.168.226.254 |
| Cliente | Windows 11 | Prueba de conexión PPPoE | DHCP |

## Versiones

|Componente |	Versión |
|-----------|---------|
|Windows | Server	2022 |
|Rocky Linux	| 9.9 |
|FreeIPA	| 4.12.2 |
|FreeRADIUS	| 3.0.21 |

## Tecnologías

Windows Server (AD DS, DNS, NPS), PowerShell, Rocky Linux 9, FreeIPA, FreeRADIUS, LDAP, RADIUS, MS-CHAPv2, MikroTik RouterOS, PPPoE, VirtualBox.

## Cómo funciona

1. El cliente se conecta por PPPoE con su usuario y clave.
2. El MikroTik envía la solicitud RADIUS al servidor principal (NPS), que valida contra Active Directory.
3. NPS responde con la autorización: según el grupo del usuario envía un atributo específico del fabricante (`Mikrotik-Rate-Limit`) con el límite de velocidad.

| Grupo de AD | Límite |
|-------------|--------|
| Internet-Users | 10M/10M |
| Internet-Admins | 100M/100M |

4. **Failover:** si NPS no responde dentro de 5 segundos (timeout), el MikroTik consulta a FreeRADIUS, que valida contra FreeIPA usando el hash NT del usuario (`ipaNTHash`) para completar MS-CHAPv2.

## Pasos principales

1. **Windows Server:** nombre, IP fija, rol AD DS, bosque `lab.local`, grupos y usuarios con PowerShell.
2. **NPS:** cliente RADIUS para el MikroTik y dos políticas de red (una por grupo) con el atributo de límite de velocidad.
3. **FreeIPA:** instalación en Rocky Linux, reino `LAB.LOCAL`, usuario de prueba y generación de hashes.
4. **MikroTik CHR:** bridge, DHCP, NAT, RADIUS con dos servidores, perfiles PPP y servidor PPPoE.
5. **FreeRADIUS:** módulo LDAP contra FreeIPA, `NT-Password` desde `ipaNTHash` y cliente autorizado.
6. **Pruebas:** conexión como usuario y como administrador, verificación de colas en el router y prueba de failover.

La guía completa con los comandos está en [`docs/guia-paso-a-paso.md`](docs/guia-paso-a-paso.md).

## Resultados

- Los usuarios del grupo `Internet-Users` reciben 10 Mbps y los de `Internet-Admins` 100 Mbps, aplicados dinámicamente por RADIUS (verificado en `/queue simple print` del router).
- Con el servidor Windows apagado, un usuario que existe solo en FreeIPA se autentica contra el servidor Linux.

## Capturas

| Descripción | Imagen |
|-------------|--------|
| Dominio y servicio DNS en Windows Server | ![dominio](capturas/01-dominio.png) |
| Políticas de red en NPS | ![nps](capturas/02-nps-politicas.png) |
| Instalación de FreeIPA | ![freeipa](capturas/03-freeipa.png) |
| Configuración del MikroTik | ![mikrotik](capturas/04-mikrotik.png) |
| Cola dinámica con el límite aplicado | ![cola](capturas/05-queue.png) |
| Prueba de failover | ![failover](capturas/06-failover.png) |

## Problemas encontrados y soluciones

| Problema | Causa | Solución |
|----------|-------|----------|
| Error al crear usuarios en AD | La clave contenía el nombre de usuario y no cumplía la política de complejidad | Usar claves que no incluyan el nombre de usuario |
| `radiusd` no arrancaba | Faltaban los certificados del módulo EAP y el módulo `freeradius-ldap` | Ejecutar `./bootstrap` e instalar `freeradius-ldap` |
| Atributo de velocidad mal configurado en NPS | El valor incluía el nombre del atributo | Cargar solo el límite (`10M/10M`) |
| FreeRADIUS no validaba a los usuarios de FreeIPA | La clave inicial estaba expirada y no había hash NT | Cambiar la clave con `kinit` para generar los hashes |
| No existía el comando `radiusclient-add` en `ipa` | El módulo RADIUS integrado de FreeIPA no se usó | Instalar el FreeRADIUS estándar y configurar el módulo LDAP |

## Limitaciones conocidas

- El failover solo se activa por **timeout**. Si NPS responde `Access-Reject`, el router no consulta al servidor secundario, por lo que un usuario debe existir en ambos directorios para tener redundancia real.
- Se usa la cuenta Directory Manager para consultar LDAP, lo cual da más permisos de los necesarios.
- MS-CHAPv2 se considera débil y los certificados son de prueba.
- Active Directory y FreeIPA comparten el nombre de dominio `lab.local`, algo aceptable en un laboratorio pero no en producción.

## Mejoras propuestas y escalado a 10.000 usuarios

Propuesta teórica para un proveedor de internet inalámbrico (WISP) de mayor tamaño:

| Necesidad | Herramienta |
|-----------|-------------|
| Alta disponibilidad | Keepalived con IP virtual y dos servidores RADIUS |
| Respaldo local | Usuario local o User Manager de MikroTik, solo como excepción |
| Límites persistentes | Redis y scripts Lua para el estado de consumo |
| Auditoría | Syslog centralizado y Graylog |
| Autenticación multifactor | TOTP (Google Authenticator) validado por el sistema AAA |

También: cuenta de servicio LDAP de solo lectura, EAP-TLS o PEAP con certificados reales y dominios separados para AD y FreeIPA.

## Seguridad

Todas las contraseñas y secretos compartidos de este repositorio fueron reemplazados por marcadores.

## Autores

Gestión y seguridad en redes, UTN FRLP. Documentación y publicación: Lautaro Frias · [LinkedIn](https://linkedin.com/in/lautaro-frias-lf23) · [GitHub](https://github.com/lautarofrias25)
