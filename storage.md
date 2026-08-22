# Solución para el Almacenamiento

> **Autor:** _NElson Steven Rivs Tobar_

## Problema: Criticidad de los Fallos de Disco para la Continuidad del Negocio

InnovaCloud Solutions actualmente sufre fallos de disco en su servidor principal sin ningún mecanismo de redundancia. Esto representa un riesgo crítico para la continuidad del negocio por las siguientes razones:

1. **Pérdida de Datos Irrecuperable**: Sin redundancia, un solo fallo de disco puede eliminar información de clientes, configuraciones y datos operativos sin posibilidad de recuperación.
2. **Interrupción del Servicio (Downtime)**: Cada fallo obliga a detener operaciones mientras se restaura desde backups (si existen), generando pérdidas económicas y de reputación.
3. **Incumplimiento de SLAs**: Como empresa de servicios en la nube, InnovaCloud depende de la disponibilidad continua; los fallos de disco ponen en riesgo los acuerdos de nivel de servicio con sus clientes.
4. **Costo de Recuperación**: Reconstruir datos perdidos manualmente o desde backups antiguos es costoso en tiempo y recursos técnicos.
5. **Riesgo Reputacional**: La pérdida de datos de clientes en una empresa de infraestructura cloud daña gravemente la confianza del mercado.

---

## Propuesta de Solución: Implementación de RAID 10

### ¿Por qué RAID 10 (1+0)?

Se propone **RAID 10** (combinación de espejo + fragmentación) como solución para el servidor principal de InnovaCloud Solutions:

| RAID | Redundancia | Rendimiento | Capacidad Usable | Recomendado para |
|------|-------------|-------------|-------------------|-------------------|
| RAID 1 | Alta (espejo) | Lectura buena, escritura normal | 50% | Servidores pequeños, backups críticos |
| RAID 5 | Media (paridad) | Buena lectura, escritura más lenta | (n-1)/n discos | Almacenamiento de propósito general |
| **RAID 10** | **Alta (espejo + stripe)** | **Excelente lectura/escritura** | **50%** | **Servidores de producción críticos** |

**Justificación de la elección**:
- Combina la **redundancia de RAID 1** (tolera fallo de disco sin pérdida de datos) con el **rendimiento de RAID 0** (velocidad de lectura/escritura).
- Es ideal para un servidor de producción como el de InnovaCloud, donde tanto la **disponibilidad** como el **rendimiento** son críticos (a diferencia de RAID 5, que tiene penalización de escritura por cálculo de paridad).
- Puede tolerar múltiples fallos de disco simultáneos, siempre que no ocurran en el mismo par espejado.
- Reconstrucción (rebuild) más rápida que RAID 5 ante un fallo, reduciendo la ventana de riesgo.

---

## Implementación con `mdadm`

### Paso 1: Instalar mdadm

```bash
sudo apt update
sudo apt install mdadm -y
```

### Paso 2: Identificar los discos disponibles

```bash
# Listar discos y particiones
lsblk

# Ver detalles de cada disco
sudo fdisk -l
```

Ejemplo: se asume que se cuenta con 4 discos: `/dev/sdb`, `/dev/sdc`, `/dev/sdd`, `/dev/sde`.

### Paso 3: Crear el arreglo RAID 10

```bash
sudo mdadm --create --verbose /dev/md0 \
  --level=10 \
  --raid-devices=4 \
  /dev/sdb /dev/sdc /dev/sdd /dev/sde
```

### Paso 4: Verificar el estado del arreglo

```bash
# Ver estado general del RAID
cat /proc/mdstat

# Ver detalles completos del arreglo
sudo mdadm --detail /dev/md0
```

### Paso 5: Formatear y montar el arreglo

```bash
# Crear sistema de archivos
sudo mkfs.ext4 /dev/md0

# Crear punto de montaje
sudo mkdir -p /mnt/raid10

# Montar el arreglo
sudo mount /dev/md0 /mnt/raid10

# Verificar montaje
df -h /mnt/raid10
```

### Paso 6: Guardar la configuración para persistencia

```bash
# Guardar configuración del RAID
sudo mdadm --detail --scan | sudo tee -a /etc/mdadm/mdadm.conf

# Actualizar initramfs
sudo update-initramfs -u

# Agregar montaje automático en /etc/fstab
echo '/dev/md0 /mnt/raid10 ext4 defaults 0 0' | sudo tee -a /etc/fstab
```

---

## Monitoreo y Mantenimiento

### Comandos de administración diaria:

```bash
# Verificar estado de salud del RAID
sudo mdadm --detail /dev/md0

# Monitorear el arreglo en tiempo real
watch cat /proc/mdstat

# Simular fallo de un disco (pruebas)
sudo mdadm /dev/md0 --fail /dev/sdc

# Remover disco fallido
sudo mdadm /dev/md0 --remove /dev/sdc

# Agregar disco de reemplazo
sudo mdadm /dev/md0 --add /dev/sdf
```

### Configurar alertas por correo ante fallos:

```bash
sudo nano /etc/mdadm/mdadm.conf
# Agregar línea:
# MAILADDR admin@innovacloud.com

sudo systemctl restart mdadm
```

---

## Cómo Resuelve la Necesidad de Redundancia

✅ **Tolerancia a fallos**: Si un disco falla, los datos permanecen disponibles desde su espejo, sin interrupción del servicio.  
✅ **Cero downtime durante reconstrucción**: El sistema sigue operando mientras se reconstruye el disco reemplazado.  
✅ **Rendimiento óptimo**: El striping distribuye la carga de lectura/escritura entre discos, ideal para las operaciones de InnovaCloud.  
✅ **Escalabilidad**: Permite agregar más pares de discos según crezca la demanda de almacenamiento.  
✅ **Continuidad del negocio garantizada**: Se elimina el riesgo de pérdida total de datos ante un fallo individual de disco.
