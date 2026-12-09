CentOS Stream 9 - Análisis de Logs y Eventos
Objetivo
Aprender a identificar eventos, accesos y registros del sistema operativo Linux utilizando herramientas de auditoría y monitoreo.

Herramientas utilizadas
last
lastlog
journalctl
Historial de Inicios de Sesión
Comando
last
Hallazgos
Se identificaron:

Inicios de sesión de usuarios.
Reinicios del sistema.
Fechas y horas de actividad.
Sesiones locales registradas.
Análisis
El comando permite reconstruir parte de la actividad histórica del sistema operativo.

Último Acceso de Usuarios
Comando
lastlog
Hallazgos
Usuarios observados:

root
usuario principal del laboratorio
usuario de pruebas
usuarios de servicio
Muchos usuarios de servicio mostraron:

Nunca ha iniciado sesión
Análisis
Los usuarios de servicio son utilizados por aplicaciones y normalmente no requieren acceso interactivo.

Eventos Recientes del Sistema
Comando
journalctl -n 20
Hallazgos
Eventos observados:

Inicio de servicios.
Detención de servicios.
Actividad del gestor de paquetes.
Eventos administrados por systemd.
Servicios identificados
systemd
dnf
pmie_farm_check
Análisis
El journal almacena información relevante para administración, monitoreo e investigación de incidentes.

Conceptos Aprendidos
Log
Registro generado por el sistema operativo o una aplicación.

Auditoría
Proceso de revisión de actividades para validar seguridad y cumplimiento.

Journal
Sistema de registros centralizado administrado por systemd.

Evidencia Digital
Información almacenada en registros que puede ser utilizada para análisis e investigación.

Aplicación en Ciberseguridad
Los logs permiten:

Detectar accesos sospechosos.
Investigar incidentes.
Analizar actividad de usuarios.
Monitorear servicios críticos.
Validar eventos del sistema.
Aprendizajes
Consulta de sesiones de usuarios.
Revisión de accesos registrados.
Identificación de usuarios de servicio.
Uso de journalctl.
Interpretación básica de eventos del sistema.
Introducción al análisis forense basado en registros.
Conclusión
Durante esta práctica se realizó un análisis básico de registros en CentOS Stream 9 mediante herramientas nativas de Linux. 
Los logs constituyen una de las principales fuentes de información utilizadas en administración de sistemas y ciberseguridad para investigación, 
auditoría y monitoreo.
