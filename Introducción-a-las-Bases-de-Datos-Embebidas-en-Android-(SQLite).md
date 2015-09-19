# Bases de datos en Android.
Android Provee soporte para bases de datos **SQLite**. La manera recomendada para crear y acceder a las bases de datos es através de una subclase de **SQLiteOpenHelper**.

***

>>
**Nota:** Las bases de datos son privadas para la aplicación y solo son accedidas por todas las clases dentro de la aplicación en la que es creada.<sup>1</sup>

***

La clase **SQLiteOpenHelper** provee dos métodos abstractos que deben ser sobreescritos:

1. **onCreate:** En este método deben incluirse las operaciones de creación de tablas y carga de datos iniciales en la base de datos.
2. **onUpgrade:** En este método se incluyen las instrucciones de creación de tablas, modificación de tablas ó eliminación de tablas en una base de datos existente.

Los pasos necesarios para crear, acceder y actualizar una base de datos SQLite en Android se resumen acontinuación:

1. Crear una subclase de **SQLiteOpenHelper**.
2. Crear un constructor para la clase creada en el paso anterior. el constructor es personalizado, se sugiere que tenga como parámetros un **String** con el nombre de la base de datos y un entero que representa la versión.

## Ejemplo

En este ejemplo se utiliza el elemento **Chronometer** definido en Android, los registros del cronómetro serán almacenados en una base de datos SQLite.

1. En **Android Studio** ó  **Eclipse** cree un nuevo proyecto llamado **Cronometro** (se ha omitido el acento intencionalmente) con la siguiente configuración:

 * **package name:** com.prueba.cronometro
 * **Minimun SDK:** API 10: Android 2.3.3
 * En el diálogo **Ad an Activity to mobile** seleccionar **Blank Activity**
 * **Activity Name:** CronometroActivity.
 * **Layout Name:** layout_cronometro.
  

***
##**Referencias**

1. [Opciones de Almacenamiento (Bases de Datos)](http://developer.android.com/guide/topics/data/data-storage.html#db)

***


