# Configuración de Android Studio para el control de versiones con Git.

En este corto tutorial se describen los pasos necesarios para configurar el control de versiones en Android Studio a través de Git.

1. Descargar e instalar [Git](https://git-scm.com/downloads).
2. Configurar las variables de entorno para incluir la ruta de instalación de Git. Para esto debe seguir los siguientes pasos en Windows:
2.1. Ir a inicio, hacer click derecho en "equipo" o "My computer".
2.2. Ir a Configuración avanzada del sistema>Variables de entorno
2.3. En la división "Variables del sistema" hacer click en "Nueva".
2.4. En "Nombre de la Variable" escribir GIT_HOME
2.5. En "valor de la Variable" escribir la ruta a la instalación de los binarios de Git, por ejemplo: "C:\Program Files\Git\bin"
2.6. Seleccionar la variable "path" y hacer click en "Editar..."
2.7. Editar el valor de la variable colocando al final lo siguiente; ;%GIT_HOME%


