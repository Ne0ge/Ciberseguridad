CentOS Stream 9 - Redes y Puertos
Objetivo
Aprender a identificar la configuración de red, rutas, resolución DNS y puertos abiertos utilizando herramientas nativas de Linux.

Herramientas utilizadas
ip addr
ip route
ss -tuln
ping
host
dig
Interfaces de Red
Comando
ip addr
Análisis
Permite visualizar:

Interfaces de red.
Direcciones IPv4.
Direcciones IPv6.
Estado de las interfaces.
Hallazgos
Interfaz loopback (lo).
Interfaz principal de red.
Configuración IPv4 activa.
Tabla de Rutas
Comando
ip route
Análisis
Permite conocer cómo el sistema decide enviar tráfico hacia otras redes.

Hallazgos
Gateway predeterminado identificado.
Red local configurada.
Ruta hacia Internet disponible.
Puertos y Servicios
Comando
ss -tuln
Análisis
Permite identificar puertos abiertos y servicios escuchando conexiones.

Información obtenida:

Puertos TCP activos.
Puertos UDP activos.
Servicios escuchando conexiones de red.
Pruebas de Conectividad
Comando
ping -c 4 8.8.8.8
Análisis
Verifica conectividad IP hacia Internet.

Comando
ping -c 4 google.com
Análisis
Verifica conectividad y funcionamiento de DNS.

Resolución DNS
Comando
host google.com
o

dig google.com
Análisis
Permite resolver nombres de dominio a direcciones IP.

Conceptos Aprendidos
IPv4
Dirección utilizada para identificar dispositivos dentro de una red.

Gateway
Punto de salida hacia otras redes o Internet.

DNS
Sistema encargado de convertir nombres de dominio en direcciones IP.

Puerto
Punto lógico utilizado por servicios para recibir comunicaciones.

Servicio
Aplicación que escucha conexiones a través de puertos específicos.

Aplicación en Ciberseguridad
Las tareas de reconocimiento de red permiten:

Identificar servicios expuestos.
Detectar configuraciones incorrectas.
Verificar conectividad.
Comprender el flujo de red.
Preparar actividades de monitoreo y análisis.
Aprendizajes
Interpretación de interfaces de red.
Comprensión de rutas.
Identificación de puertos abiertos.
Verificación de conectividad.
Uso de herramientas DNS.
Introducción al análisis de red en Linux.
Conclusión
Durante esta práctica se analizaron los componentes básicos de red en CentOS Stream 9,
incluyendo direcciones IP, rutas, puertos y resolución DNS.
Estas actividades constituyen una base fundamental para la administración de sistemas y la ciberseguridad.
