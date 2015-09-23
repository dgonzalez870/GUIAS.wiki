# Configuración de Android Studio para el control de versiones con Git.

En este corto tutorial se describen los pasos necesarios para configurar el control de versiones en Android Studio a través de Git.

1. Descargar e instalar [Git](https://git-scm.com/downloads).
2. Configurar las variables de entorno para incluir la ruta de instalación de Git. Para esto debe seguir los siguientes pasos en **Windows**:
  1. Ir a inicio, hacer click derecho en **"equipo" o "My computer"**.
  2. Ir a **Configuración avanzada del sistema>Variables de entorno**
  3. En la división **"Variables del sistema"** hacer click en **"Nueva"**.
  4. En **"Nombre de la Variable"** escribir **GIT_HOME**
  5. En **"valor de la Variable"** escribir la ruta a la instalación de los binarios de Git, por ejemplo: **"C:\Program Files\Git\bin"**
  6. Seleccionar la variable **"path"** y hacer click en **"Editar..."**
  7. Editar el valor de la variable colocando al final lo siguiente: **;%GIT_HOME%**
  8. Hacer click en Aceptar.
  9. Para verificar que la configuración es correcta ir a la línea de comandos y escribir la siguiente instrucción: **git --version**, debe aparecer: **git version...**.
3. En **Android Studio** ir a **File>Settings** o a través de las teclas **Ctrl+Alt+S**, ir al menú **Version Control>Git**, en la parte superior derecha hacer click en **Test**, debe aparecer el mensaje **"Git executed successfully"**
4. En la barra de menus seleccionar **VCS** y hacer click en **Enable Version Control Integration** y seleccionar **Git**.

##Clonar un Repositorio

1. Copiar la ruta del repositorio.
![copiar](https://github.com/dgonzalez870/GUIAS/blob/master/shareGit/urlRepo.png)
2. Iniciar Android Studio, ir a **File>New>Project from Version Control>Git**.
![nuevo](https://github.com/dgonzalez870/GUIAS/blob/master/shareGit/git_import_proy.png)
3. En el diálogo copiar la ruta al repositorio del proyecto.
![dialogo](https://github.com/dgonzalez870/GUIAS/blob/master/shareGit/dialogoClone.png)

## Asociar un proyecto a un repositorio GitHub

###Por línea de comandos
1. Crear un proyecto en **Android Studio**.
2. Utilizando la línea de comandos ir a la carpeta del proyecto.
3. Escribir el comando **git init**, con esto se inicializa un repositorio git local para el proyecto.
4. Escribir el comando **git add .**, con esto se añaden todos los archivos al repositorio local a la espera del commit.
5. Escribir el comando **git commit -m "mensaje del commit"**. La opción **-m** permite añadir un mensaje. 
6. Crear un repositorio en [github](https://github.com/) y copiar la **url**.
7. Escribir el comando **git remote add origin https://github.com/usuario/repositorio.git** donde usuario debe ser el nombre del **usuario registrado en github** y **repositorio** es el nombre de un repositorio en **github**, con esto se configura el repositorio remoto.
8. Escribir el comando **git remote -v**, con este se verifica la configuración anterior.
9. Para cargar los cambios al repositorio remoto que se ha establecido momo origen debe escribirse el comando **git push origin master**
10. Introducir el nombre de usuario y contraseña.

###Por la interfaz gráfica de Android Studio
1. En **Android Studio** ir a **File>Settings>Version Control**, si no ha sido registradio el proyecto debe aparecer bajo **unregistered roots**, seleccionar el proyecto y hacer click sobre el símbolo **+** y luego en **Ok**. 
2. En **Android Studio** en la barra de menus seleccionar **VCS** y hacer click en **Enable Version Control Integration** y seleccionar **Git**.

