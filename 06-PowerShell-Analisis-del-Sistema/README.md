PowerShell - Análisis del Sistema
Objetivo
Aprender a utilizar PowerShell para obtener información del sistema operativo, procesos y recursos del equipo utilizando herramientas nativas de Windows.

Herramientas utilizadas
Get-ComputerInfo
Get-Process | Sort-Object CPU -Descending
Información del Sistema
Comando
Get-ComputerInfo
Hallazgos
Información detallada del sistema operativo.
Información de BIOS.
Arquitectura de 64 bits.
Información del usuario registrado.
Configuración general del sistema.
Análisis
PowerShell permite recopilar información avanzada del sistema operativo y del hardware instalado.

Análisis de Procesos
Comando
Get-Process | Sort-Object CPU -Descending
Procesos observados
msedgewebview2
explorer
chrome
WhatsApp
svchost
copilotapp
Análisis
Los procesos fueron ordenados por consumo de CPU para identificar qué aplicaciones utilizan más recursos del sistema.

Conceptos Aprendidos
PowerShell
Herramienta de automatización y administración avanzada desarrollada por Microsoft.

Proceso
Instancia de un programa que se encuentra en ejecución dentro del sistema operativo.

CPU
Unidad encargada de ejecutar instrucciones y procesar información.

Consumo de CPU
Cantidad de tiempo de procesamiento utilizada por una aplicación o servicio.

Diferencias entre CMD y PowerShell
CMD
Consola tradicional de Windows.
Funcionalidad básica de administración.
PowerShell
Administración avanzada.
Automatización mediante scripts.
Manejo de objetos.
Capacidades ampliadas de análisis.
Aprendizajes
Uso básico de PowerShell.
Obtención de información del sistema.
Identificación de procesos activos.
Análisis de consumo de CPU.
Diferencias entre CMD y PowerShell.
Conclusión
PowerShell es una herramienta fundamental para la administración de sistemas Windows y para tareas de análisis en ciberseguridad, permitiendo obtener información detallada del sistema de manera eficiente.
