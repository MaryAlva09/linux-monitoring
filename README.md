# Sistema de Monitoreo y Seguridad en Linux

Proyecto implementado en Debian utilizando Logwatch y Fail2ban
para monitoreo de logs y protección contra ataques de fuerza bruta.

## Tecnologías
- Debian Linux
- Logwatch
- Fail2ban
- Bash

## Funcionalidades
- Análisis de logs del sistema
- Reportes diarios
- Protección del servicio SSH
- Scripts de monitoreo

## Flujo del sistema
1. El sistema genera logs
2. Logwatch analiza eventos
3. Fail2ban bloquea IPs sospechosas
4. Scripts facilitan la revisión

## Evidencia de funcionamiento

- Logwatch genera reportes diarios enviados por correo electrónico
- Fail2ban protege el servicio SSH bloqueando intentos sospechosos

