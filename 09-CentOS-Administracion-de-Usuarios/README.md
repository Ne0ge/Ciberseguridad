CentOS Stream 9 - Administración de Usuarios y Grupos
Objetivo
Aprender a administrar usuarios y grupos en Linux utilizando privilegios de administrador (root), comprendiendo conceptos básicos de control de acceso y gestión de identidades.

Herramientas utilizadas
su -
id
groups
useradd
passwd
groupadd
usermod
chown
ls -l
Cambio a Usuario Root
Comando
su -
Resultado
Acceso exitoso a la cuenta root.

Análisis
El usuario root posee privilegios completos sobre el sistema operativo Linux y puede realizar tareas administrativas avanzadas.

Identificación de Usuario y Grupos
Comandos
id
groups
Hallazgos
Usuario principal del laboratorio.
Grupo principal asociado al usuario.
Identificador de usuario (UID).
Identificador de grupo (GID).
Análisis
Linux asigna identificadores únicos a usuarios y grupos para controlar permisos y acceso a recursos.

Creación de Usuario
Comando
useradd analista
Verificación
cat /etc/passwd | grep analista
Análisis
Se creó una cuenta de usuario para pruebas de administración y seguridad.

Asignación de Contraseña
Comando
passwd analista
Análisis
Permite establecer credenciales de acceso para la nueva cuenta.

Creación de Grupo
Comando
groupadd ciberseguridad
Verificación
cat /etc/group | grep ciberseguridad
Análisis
Los grupos permiten organizar usuarios y simplificar la asignación de permisos.

Asociación de Usuario a Grupo
Comando
usermod -aG ciberseguridad analista
Verificación
groups analista
Análisis
El usuario fue agregado a un grupo secundario para compartir permisos y recursos.

Administración de Propietarios
Creación de Archivo
touch reporte.txt
Verificación
ls -l reporte.txt
Cambio de Propietario
chown analista reporte.txt
Verificación
ls -l reporte.txt
Análisis
Cada archivo en Linux tiene un propietario y un grupo asociados, los cuales determinan quién puede acceder o modificar el recurso.

Conceptos Aprendidos
Root
Cuenta administrativa con control total sobre el sistema.

Usuario
Entidad utilizada para autenticarse y acceder a recursos.

Grupo
Conjunto de usuarios que comparten permisos similares.

UID
Identificador único asignado a cada usuario.

GID
Identificador único asignado a cada grupo.

Propietario
Usuario responsable de un archivo o directorio.

Aprendizajes
Uso de privilegios administrativos.
Creación de usuarios.
Creación de grupos.
Asociación de usuarios a grupos.
Gestión de propietarios de archivos.
Comprensión del modelo de seguridad de Linux.
Conclusión
Durante esta práctica se realizó la administración básica de usuarios y grupos en CentOS Stream 9, comprendiendo conceptos fundamentales de identidad, control de acceso y seguridad en sistemas Linux.
