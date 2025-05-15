#  Crear Repositorio Local y Subirlo a GitHub
## Requisitos previos

-Tener una cuenta en [GitHub](https://github.com/).

-Tener instalado Git.

-Usar una carpeta local donde ya tengamos archivos (en este caso, donde está el programa HelloWorld.java).

## 1.Configurar Git con tu cuenta de GitHub

```
git config --global user.name "JesusButistaRn"
```
-Reemplaza por tu nombre de usuario real.
-Ahora configura tu correo (el mismo que usas en GitHub)

```
git config --global user.email "124051461@upq.edu.mx"
```
-Puedes verificar que todo esté bien con

```
git config --global --list
```

## 2.Ubícate en la carpeta de tu proyecto, por ejemplo

```
cd \Users\jevb0\Desktop\PO
```
-Inicializa el repositorio con

```
git init
```
-Verás un mensaje como

```
Initialized empty Git repository in C:\Users\jevb0\Desktop\PO
```
-Con el comando ll puedes verificar que se haya creado la carpeta .git.

## 3.Para ver el estado actual del repositorio

```
git status
```
-al principio verás algo así

```
No commits yet
Untracked files:
  HelloWorld.java
```

## 4.Git crea por defecto una rama llamada master, pero actualmente se recomienda usar main como nombre por defecto. Puedes cambiarla así

```
git branch -M main
```
-Verifica con

```
git status
```

## 5.Crear un archivo .gitignore
-Este archivo evita que ciertos archivos se suban al repositorio.
-Crea el archivo con vim

```
vim .gitignore
```
-Pulsa i para editar y escribe los nombres de los archivos a ignorar

```
file.txt
file2.txt
```
-Guarda y sal con: Esc, luego :wq
-Los archivos listados en .gitignore no se subirán a GitHub.

## 6. Agregar archivos y realizar el primer commit

-Agrega todos los archivos al área de preparación

```
git add .
```
-Haz tu primer commit con un mensaje

```
git commit -m "Creamos el archivo de JAVA"
```
-Puedes verificar nuevamente con

```
git status
```

## 7.Acontinuacon debes agregar un Commit, con esto puedes saber quien edito o realizo cambios en tu repositorio 

-La forma de escribir el comadno es git commit -m "Mensaje". Por ejemplo

```
git commit -m "Creamos el archivo de JAVA"
```
-Recuerda de preferencia realizar siempre los commits

-Puedes ver el estado de tu repositorio con el comando de git status en cualquier momento

-De esta manera creamos un repositorio local.


# Vincular cuenta de GitHub para subir repositorios locales (Llaves de acceso SSH).

-Para subir un repositorio local a GitHub de forma segura, podemos utilizar llaves SSH. A continuación se muestra cómo hacerlo desde la terminal Cmder.

## 1. Tener cuenta y repositorio en GitHub

-Primero debes tener una cuenta en GitHub. Si ya tienes cuenta, sigue estos pasos:

1_Inicia sesión en tu cuenta de GitHub.

2_Da clic en tu perfil (parte superior derecha) y selecciona "Your repositories".

3_Pulsa el botón "New" para crear un nuevo repositorio.

4_Asigna un nombre y elige si será público o privado.

4_Haz clic en "Create repository".

## 2. Generar la llave SSH desde Cmder

-Abre la terminal Cmder y escribe el siguiente comando (usando tu correo vinculado a GitHub)

```
ssh-keygen -t ed25519 -C "124051461@upq.edu.mx"
```
-Este comando generará una nueva llave SSH. Presiona Enter para aceptar las rutas por defecto y asignar una contraseña si deseas

## 3. Acceder a la carpeta .ssh
-Con el siguiente comando ingresamos a la carpeta donde se guardó la llave SSH

```
cd .ssh
```
-Verificamos los archivos generados con

```
ll
```
-Deberías ver algo así

```
id_ed25519
id_ed25519.pub
```
-Ahora abrimos el archivo de la clave pública

```
cat id_ed25519.pub
```
-Copia todo el texto que aparece. Esta es la clave que usarás en GitHub.

## 4. Agregar la clave SSH a tu cuenta de GitHub

-Ve a GitHub y entra a Settings (Configuración).

-Busca el apartado "SSH and GPG keys".

-Da clic en "New SSH key".

-Coloca un nombre (ejemplo: "Clave Cmder") y pega el contenido copiado del archivo .pub.

-Presiona el botón "Add SSH key".

## 5. Activar el agente SSH y agregar la clave

-En la terminal, escribe el siguiente comando

```
eval "$(ssh-agent -s)"
```
-Después agrega la clave

```
ssh-add id_ed25519
```
-Si todo va bien, se agregará correctamente.

-Puedes verificar la conexión con

```
ssh -T git@github.com
```
-Si se muestra un mensaje como

```
Hi TuUsuario! You've successfully authenticated...
```
-significa que todo está correcto.

## 6. Agregar conexión remota a GitHub

-Desde la carpeta de tu proyecto (donde está tu programa Java, por ejemplo), escribe el siguiente comando

```
git remote add origin git@github.com:TuUsuario/TuRepositorio.git
```
-Cambia TuUsuario y TuRepositorio por tu información real.

## 7. Subir archivos al repositorio

-Para subir los archivos por primera vez, escribe

```
git push -u origin main
```
-Si en el futuro haces cambios, puedes usar solamente

```
git push
```
-Y para descargar cambios desde GitHub, puedes usar

```
git pull
```
-Si no hubo cambios, se mostrará

```
Already up to date.
```
-Si seguiste todos los pasos, tu repositorio ahora está en GitHub, y puedes continuar trabajando de manera segura con control de versiones.

