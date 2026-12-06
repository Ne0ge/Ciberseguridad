CentOS Stream 9 - Reconocimiento Básico
Objetivo
Conocer la estructura básica de un sistema Linux CentOS Stream 9 mediante comandos de administración y reconocimiento del sistema.

Herramientas utilizadas
whoami
hostname
pwd
uname -a
cat /etc/os-release
ip addr
df -h
free -m
cat /etc/passwd
Identificación del Usuario
Comando
whoami
Resultado
[usuario_del_laboratorio]
Análisis
Permite identificar el usuario actualmente conectado al sistema.

Identificación del Equipo
Comando
hostname
Resultado
[hostname_oculto]
Análisis
Permite conocer el nombre asignado al sistema Linux.

Directorio Actual
Comando
pwd
Resultado
/home/[usuario]
Análisis
Muestra la ubicación actual dentro del sistema de archivos.

Información del Kernel
Comando
uname -a
Hallazgos
Kernel Linux versión 5.14
Arquitectura x86_64
Sistema GNU/Linux
Análisis
El kernel es el núcleo del sistema operativo y administra la comunicación entre software y hardware.

Información del Sistema Operativo
Comando
cat /etc/os-release
Resultado
CentOS Stream 9
Análisis
Se identificó la distribución Linux utilizada durante el laboratorio.

Configuración de Red
Comando
ip addr
Hallazgos
Interfaz loopback (lo)
Interfaz principal de red (enp0s3)
Configuración IPv4 activa
Configuración IPv6 activa
Análisis
Las interfaces de red permiten la comunicación del sistema con otros equipos y servicios.

Almacenamiento
Comando
df -h
Hallazgos
Sistema raíz con aproximadamente 17 GB de capacidad
Espacio libre disponible
Uso del almacenamiento inferior al 60%
Análisis
Permite monitorear la utilización del almacenamiento y detectar posibles problemas de capacidad.

Memoria RAM
Comando
free -m
Hallazgos
Aproximadamente 4 GB de memoria RAM
Swap configurado
Memoria disponible para nuevas aplicaciones
Análisis
La memoria RAM es utilizada por los procesos en ejecución y por el sistema operativo.

Usuarios del Sistema
Comando
cat /etc/passwd
Hallazgos
Usuarios identificados:

Usuarios locales del laboratorio
Usuarios de servicio del sistema
Usuarios de servicio observados:

mysql
sshd
grafana
postfix
dnsmasq
Análisis
Linux utiliza cuentas de servicio para ejecutar aplicaciones de forma separada y segura.

Aprendizajes
Identificación del usuario actual.
Reconocimiento del sistema operativo.
Interpretación básica del kernel Linux.
Identificación de interfaces de red.
Monitoreo de almacenamiento y memoria.
Comprensión de usuarios locales y usuarios de servicio.
Introducción a la administración de sistemas Linux.

Conclusión
Durante esta práctica se realizó un reconocimiento básico de un sistema CentOS Stream 9, 
identificando componentes clave del sistema operativo, red, almacenamiento, memoria y usuarios.
Estas tareas constituyen una base fundamental para la administración de sistemas Linux y el aprendizaje de ciberseguridad.
