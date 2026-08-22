# Desafío InnovaCloud Solutions — Optimización de Infraestructura de Red

**Universidad Don Bosco — Facultad de Ingeniería — Escuela de Computación**
**Materia:** Administración e Implementación de Servicios de Red con Sistemas Operativos Libres (ASI104 G01T)
**Docente:** Mtra. Ingrid Rubenia Vela Recinos
**Ciclo:** 02/2026

---

## 🏢 Sobre este Repositorio

Este repositorio documenta la solución integral propuesta por **Nelson Rivas** — equipo consultor de TI contratado por **InnovaCloud Solutions** para diagnosticar y resolver problemáticas críticas en su infraestructura de red, almacenamiento, gestión de software y diagnóstico de servicios.

## 👥 Equipo Consultor

| Nombre | Rol / Sección Responsable |
|--------|---------------------------|
| _Nelson Steven Rivas Tobar_ | Almacenamiento (`storage.md`) |
| _Nelson Steven Rivas Tobar_ | Gestión de Paquetes (`packages.md`) |
| _Nelson Steven Rivas Tobar_ | Configuración de Red (`networking.md`) |
| _Nelson Steven Rivas Tobar_ | Diagnóstico de Red (`diagnostics.md`) |
| _Nelson Steven Rivas Tobar_ | Coordinación / Integración README |

---

## 📋 Resumen Ejecutivo

InnovaCloud Solutions enfrentaba cuatro problemáticas críticas en su infraestructura:

1. **Almacenamiento sin redundancia** → fallos de disco causaban pérdida de datos.
2. **Gestión manual de paquetes** → inconsistencias de versión y alto consumo de ancho de banda.
3. **Red de desarrollo mal configurada (NAT)** → dificultaba la comunicación entre máquinas virtuales y recursos corporativos.
4. **Falta de estandarización en diagnóstico** → no había un procedimiento uniforme para verificar servicios y conectividad.

Nuestra firma consultora propone una solución integral basada en buenas prácticas de administración de sistemas Linux, documentada en detalle en las siguientes secciones.

---

## 🔧 Solución Integral Propuesta

### 1. [Almacenamiento](./storage.md)
Implementación de **RAID 10** mediante `mdadm` para garantizar redundancia y continuidad del negocio ante fallos de disco, combinando alta disponibilidad con excelente rendimiento de lectura/escritura.

### 2. [Gestión de Paquetes](./packages.md)
Configuración de un **repositorio espejo (mirror) local** con `apt-mirror` / `apt-cacher-ng`, centralizando la distribución de paquetes para garantizar consistencia de versiones y optimizar el consumo de ancho de banda.

### 3. [Configuración de Red](./networking.md)
Migración del modo **NAT** al modo **Puente (Bridged)** en VirtualBox, con configuración de **IP estática mediante Netplan**, permitiendo comunicación directa entre máquinas virtuales y acceso completo a los recursos corporativos.

### 4. [Diagnóstico de Red](./diagnostics.md)
Estandarización de un protocolo de auditoría con herramientas como `nmap`, `ss`, `systemctl` e `ip`, incluyendo un script automatizado de auditoría periódica para detección proactiva de fallos.

---

## 📁 Estructura del Repositorio

```
Desafio_[NombreEquipo]_[NumeroDeOrden]/
├── README.md              # Este archivo - resumen ejecutivo e integración
├── storage.md              # Solución de almacenamiento (RAID)
├── packages.md              # Solución de gestión de paquetes (repositorio espejo)
├── networking.md              # Solución de configuración de red (Netplan/VirtualBox)
├── diagnostics.md              # Solución de diagnóstico y verificación de red
└── scripts/                 # (Opcional) Scripts de automatización
    └── audit_network.sh
```

---

## 🎥 Enlaces de Entrega

- **Repositorio de GitHub:** `[COMPLETAR CON EL ENLACE DEL REPOSITORIO]`
- **Video de la Defensa:** `[COMPLETAR CON EL ENLACE DEL VIDEO]`

---

## 🛠️ Tecnologías y Herramientas Utilizadas

- **Linux (Ubuntu Server)** — Sistema operativo base
- **mdadm** — Gestión de arreglos RAID
- **apt / apt-mirror / apt-cacher-ng** — Gestión de paquetes
- **VirtualBox** — Virtualización
- **Netplan** — Configuración de red declarativa
- **nmap, ss, systemctl, ip** — Herramientas de diagnóstico de red

---

## ✅ Conclusión

La solución propuesta por nuestra firma consultora aborda de manera integral las cuatro problemáticas identificadas en la infraestructura de InnovaCloud Solutions, aplicando buenas prácticas estándar de la industria en administración de sistemas Linux. Esta arquitectura no solo resuelve los problemas actuales, sino que sienta las bases para una infraestructura escalable, segura y mantenible a futuro.
