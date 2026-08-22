# Verificación y Diagnóstico de Red

> **Autor:** _Nelson Steven rivas tobar_

## Problema: Falta de Procedimiento Estandarizado de Auditoría

InnovaCloud Solutions no cuenta con un procedimiento estandarizado para auditar servicios activos e interfaces en sus servidores, lo que genera los siguientes inconvenientes:

1. **Detección Tardía de Fallos**: Sin monitoreo estandarizado, los problemas de conectividad se detectan solo cuando afectan a los clientes, no de forma preventiva.
2. **Superficie de Ataque Desconocida**: No saber qué puertos y servicios están activos impide identificar vulnerabilidades de seguridad y accesos no autorizados.
3. **Diagnóstico Lento e Inconsistente**: Cada técnico usa métodos distintos para diagnosticar problemas, alargando el tiempo de resolución de incidentes (MTTR).
4. **Falta de Documentación de Línea Base**: Sin una auditoría periódica, no existe un "estado normal" de referencia para comparar cuando ocurre un incidente.
5. **Riesgo de Cumplimiento**: La falta de auditorías de servicios puede incumplir políticas de seguridad y estándares de la industria (ISO 27001, SOC2, etc.).

---

## Propuesta de Solución: Kit de Herramientas de Diagnóstico Estandarizado

Se propone un protocolo estandarizado con herramientas de consola Linux, organizado en 4 categorías: **conectividad**, **puertos**, **servicios** e **interfaces**.

---

## 1. Verificación de Conectividad de Extremo a Extremo

### `ping` — Prueba de conectividad básica

```bash
# Probar conectividad hacia un host
ping -c 4 192.168.1.1

# Probar conectividad hacia internet
ping -c 4 8.8.8.8
```

### `traceroute` / `tracepath` — Ruta de paquetes

```bash
sudo apt install traceroute -y
traceroute google.com

# Alternativa integrada en la mayoría de distros
tracepath google.com
```

### `mtr` — Diagnóstico combinado (ping + traceroute en tiempo real)

```bash
sudo apt install mtr -y
mtr google.com
```

### `curl` / `wget` — Verificar acceso a servicios HTTP/HTTPS

```bash
curl -I https://www.innovacloud.com
wget --spider https://www.innovacloud.com
```

---

## 2. Identificación de Puertos Abiertos

### `nmap` — Escaneo de puertos y servicios

```bash
sudo apt install nmap -y

# Escaneo básico de puertos comunes
nmap 192.168.1.100

# Escaneo completo de todos los puertos
nmap -p- 192.168.1.100

# Escaneo con detección de versión de servicio
nmap -sV 192.168.1.100

# Escaneo de toda la subred
nmap -sn 192.168.1.0/24
```

### `ss` — Sockets activos (reemplazo moderno de netstat)

```bash
# Ver todos los puertos en escucha (TCP y UDP)
ss -tuln

# Ver conexiones establecidas
ss -t state established

# Ver con nombres de proceso asociados
sudo ss -tulnp
```

### `netstat` — Herramienta clásica (si está disponible)

```bash
sudo apt install net-tools -y
sudo netstat -tulnp
```

---

## 3. Auditoría de Servicios en Ejecución

### `systemctl` — Gestión y estado de servicios systemd

```bash
# Listar todos los servicios activos
systemctl list-units --type=service --state=running

# Ver estado de un servicio específico
systemctl status nginx

# Listar servicios habilitados al inicio
systemctl list-unit-files --type=service --state=enabled

# Ver servicios que fallaron
systemctl --failed
```

### `ps` — Procesos activos del sistema

```bash
# Ver todos los procesos en ejecución
ps aux

# Filtrar por un proceso específico
ps aux | grep nginx

# Ver árbol de procesos
ps auxf
```

### `top` / `htop` — Monitoreo en tiempo real de recursos y procesos

```bash
top
# o instalar versión mejorada:
sudo apt install htop -y
htop
```

---

## 4. Validación de Interfaces de Red Activas

### `ip` — Herramienta moderna de gestión de red

```bash
# Ver todas las interfaces y su estado
ip link show

# Ver direcciones IP asignadas
ip addr show

# Ver tabla de rutas
ip route show

# Ver estadísticas de tráfico por interfaz
ip -s link show eth0
```

### `nmcli` — NetworkManager CLI (información detallada)

```bash
# Ver estado general de dispositivos de red
nmcli device status

# Ver detalles de una conexión específica
nmcli connection show "Wired connection 1"
```

### `ethtool` — Diagnóstico a nivel de hardware de red

```bash
sudo apt install ethtool -y

# Ver estado del enlace físico (velocidad, duplex, link up/down)
sudo ethtool eth0
```

---

## Script de Auditoría Automatizada (Propuesta de Estandarización)

Se propone un script bash que centraliza todas las verificaciones en un solo reporte, ejecutable de forma periódica (cron) en todos los servidores:

```bash
#!/bin/bash
# audit_network.sh - Script de diagnóstico estandarizado InnovaCloud Solutions

REPORT="/var/log/innovacloud/network_audit_$(date +%Y%m%d_%H%M%S).log"
mkdir -p /var/log/innovacloud

echo "===== AUDITORÍA DE RED - $(date) =====" > "$REPORT"

echo -e "\n--- INTERFACES ACTIVAS ---" >> "$REPORT"
ip addr show >> "$REPORT"

echo -e "\n--- CONECTIVIDAD (Gateway) ---" >> "$REPORT"
ping -c 3 $(ip route | grep default | awk '{print $3}') >> "$REPORT" 2>&1

echo -e "\n--- CONECTIVIDAD (Internet) ---" >> "$REPORT"
ping -c 3 8.8.8.8 >> "$REPORT" 2>&1

echo -e "\n--- PUERTOS EN ESCUCHA ---" >> "$REPORT"
ss -tulnp >> "$REPORT"

echo -e "\n--- SERVICIOS ACTIVOS ---" >> "$REPORT"
systemctl list-units --type=service --state=running >> "$REPORT"

echo -e "\n--- SERVICIOS FALLIDOS ---" >> "$REPORT"
systemctl --failed >> "$REPORT"

echo -e "\n===== FIN DE AUDITORÍA =====" >> "$REPORT"
echo "Reporte generado en: $REPORT"
```

### Ejecutar y automatizar el script:

```bash
# Dar permisos de ejecución
chmod +x audit_network.sh

# Ejecutar manualmente
sudo ./audit_network.sh

# Automatizar con cron (ejecución diaria a las 6:00 AM)
sudo crontab -e
0 6 * * * /ruta/completa/audit_network.sh
```

---

## Cómo Resuelve las Necesidades de InnovaCloud Solutions

✅ **Estandarización**: Todos los técnicos siguen el mismo protocolo de 4 pasos (conectividad → puertos → servicios → interfaces).  
✅ **Detección Proactiva**: El script automatizado permite detectar anomalías antes de que afecten a los clientes.  
✅ **Trazabilidad**: Los reportes generados sirven como línea base histórica para comparar el estado de la red.  
✅ **Seguridad Mejorada**: La auditoría periódica de puertos y servicios reduce la superficie de ataque expuesta.  
✅ **Reducción de MTTR**: Un protocolo estandarizado acelera significativamente el diagnóstico ante incidentes.
