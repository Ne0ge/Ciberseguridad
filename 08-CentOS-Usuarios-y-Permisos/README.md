CentOS Stream 9 - Usuarios y Permisos
Objetivo
Aprender a crear archivos y directorios, gestionar permisos y comprender el modelo de seguridad básico de Linux mediante el uso de comandos nativos.

Herramientas utilizadas
mkdir
cd
touch
ls -l
chmod
echo
cat
tree
Creación de Directorios
Comandos
mkdir laboratorio
mkdir evidencias
mkdir scripts
Análisis
Se creó una estructura básica de trabajo para organizar archivos, evidencias y scripts de laboratorio.

Creación de Archivos
Comando
touch practica.txt
Análisis
Se creó un archivo vacío llamado practica.txt para realizar pruebas de permisos.

Visualización de Permisos
Comando
ls -l
Ejemplo observado
-rwxrwxrwx
Análisis
Linux muestra los permisos mediante una combinación de letras:

r = lectura (read)
w = escritura (write)
x = ejecución (execute)
Los permisos se dividen en:

Propietario
Grupo
Otros usuarios
Modificación de Permisos
Comando
chmod 777 practica.txt
Resultado
-rwxrwxrwx
Análisis
El permiso 777 permite:

Lectura, escritura y ejecución para el propietario.
Lectura, escritura y ejecución para el grupo.
Lectura, escritura y ejecución para cualquier otro usuario.
Consideración de Seguridad
El permiso 777 no es recomendable en entornos productivos porque permite que cualquier usuario pueda modificar el archivo.

Escritura de Información en un Archivo
Comando
echo "Mi primer laboratorio Linux" > practica.txt
Análisis
Se escribió información dentro del archivo utilizando redirección de salida.

Lectura de Archivos
Comando
cat practica.txt
Resultado
Mi primer laboratorio Linux
Análisis
El comando permite visualizar el contenido de archivos desde la terminal.

Visualización de la Estructura de Directorios
Comando
tree
Resultado
laboratorio
├── evidencias
├── practica.txt
└── scripts
Análisis
Permite visualizar la estructura de directorios de forma jerárquica.

Conceptos Aprendidos
Usuario
Entidad que interactúa con el sistema operativo.

Grupo
Conjunto de usuarios que comparten permisos similares.

Archivo
Unidad básica para almacenar información.

Directorio
Contenedor para organizar archivos y otros directorios.

Permisos
Mecanismo utilizado por Linux para controlar el acceso a recursos.

Aprendizajes
Creación de archivos y directorios.
Uso de permisos en Linux.
Modificación de permisos mediante chmod.
Escritura y lectura de archivos.
Organización de proyectos mediante directorios.
Introducción al modelo de seguridad de Linux.
Conclusión
Durante esta práctica se aprendió a gestionar archivos, directorios y permisos en CentOS Stream 9, comprendiendo conceptos fundamentales para la administración de sistemas Linux y la seguridad informática.
