# Bases de datos en Android.
Android Provee soporte para bases de datos **SQLite**. La manera recomendada para crear y acceder a las bases de datos es através de una subclase de **SQLiteOpenHelper**.

***

>>
**Nota:** Las bases de datos son privadas para la aplicación y solo son accedidas por todas las clases dentro de la aplicación en la que es creada.<sup>1</sup>

***

La clase **SQLiteOpenHelper** provee dos métodos abstractos que deben ser sobreescritos:

1. **onCreate:** En este método deben incluirse las operaciones de creación de tablas y carga d datos iniciales en la base de datos.

***
##**Referencias**

1. [Opciobes de Almacenamiento (Bases de Datos)](http://developer.android.com/guide/topics/data/data-storage.html#db)

***


