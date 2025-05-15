# Programa 01

1.Primero, nos ubicamos en una carpeta de nuestra computadora donde podamos guardar el programa. Usamos el comando cd para cambiar de directorio

```
cd /Users/LENOVO/Desktop/Programacion\ OO/Parcial1/Proyectos

``` 
2.Usamos el comando mkdir para crear una carpeta llamada Proyecto_01

```
mkdir Proyecto_01
cd Proyecto_01
``` 
3.Utilizamos el editor vim para crear un nuevo archivo llamado HelloWorld.java

```
vim HelloWorld.java
```
(Una vez dentro de vim)

-Presiona la tecla i para entrar al modo de edición.

-Escribe el siguiente código

```
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hola mundo!!");
    }
}
```
-Cuando termines, presiona la tecla Esc, y luego escribe :wq para guardar y salir.

4.Para compilar el archivo .java y generar el archivo .class, usa

```
javac HelloWorld.java
```
-Si no hay errores, se creará el archivo HelloWorld.class. Puedes verificar con
```
ll
```
5.Ahora ejecutamos el archivo compilado. No incluyas la extensión .java al ejecutar

```
java HelloWorld
```
6.En la terminal debería mostrarse el siguiente mensaje

```
Hola mundo!!
```