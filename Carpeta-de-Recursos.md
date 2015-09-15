# Recursos de la Aplicación

Los recursos de la aplicación se encuentran en el árbol del proyecto en el directorio **res**. En el directorio de recursos se pueden encontrar los siguientes elementos:

1. **Drawables:** Elementos de imágenes a ser utilizados en la interfaz gráfica.
2. **Layouts:** Elementos de presentación de la interfaz gráfica, son archivos **xml** que describen la disposición de los elementos de la interfaz gráfica.
3. **mipmap:** Directorios que contienen los iconos que identifican la aplicación.
4. **values:** Directorio de recursos genéricos definidos en archivos xml. Los recursos genéricos son de los siguientes tipos:
 * **Strings:** Guarda una lista de cadenas de texto que es mapeada en la aplicación para ser presentada en la interfaz gráfica según sea requerida.
 * **Styles:** Guarda una definición de estilos para la presentación de la interfaz gráfica.
 * **Dimen:** Guarda una lista de dimensiones para los elementos de la interfaz gráfica.

El sistema genera automáticamente una referencia los elementos presentes en el directorio de recursos, dicha referencia es in número entero que se encuentra en el archivo **R.java.** La referencia sirve para crear instancias de los recursos en tiempo de desarrollo, por ejemplo para cargar una vista a un **Activity** se utiliza la instrucción `setContentView(R.layout.nombre_layout)`, de esta manera se hace referencia a un recurso del tipo **layout** con nombre "nombre_layout".

El siguiente ejemplo muestra la definición de recursos del tipo **string** en el archivo **values>strings.xml**
```xml
<resources>
    <string name="app_name">HolaAndroid</string>
    <string name="string_saludo">¡¡Hola Android!!</string>
</resources>
```
Los strings serán referenciados en el código en forma estática, por ejemplo: `R.string.nombre_string`. 