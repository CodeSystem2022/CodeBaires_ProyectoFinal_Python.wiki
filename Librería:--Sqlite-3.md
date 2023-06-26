SQLite también es un gestor de bases de datos relacional pero con objetivos muy diferentes a MySQL, SQLServer, Oracle etc.
Este gestor de base de datos tiene por objetivo ser parte de la misma aplicación con la que colabora, es decir no cumple los conceptos de cliente y servidor.

Para entender sus usos podemos dar algunos ejemplos donde se utiliza el gestor SQLite:

- Firefox usa SQLite para almacenar los favoritos, el historial, las cookies etc.
- También el navegador Opera usa SQLite.
- La aplicación de comunicaciones Skype de Microsoft utiliza SQLite
- Los sistemas operativos Android y iOS adoptan SQLite para permitir el almacenamiento y recuperación de datos.

SQLite es Open Source y se ha instalado por defecto con Python, es decir forma parte de la biblioteca estándar, no tenemos que instalar ningún módulo con pip.

En nuestro caso lo utilizamos en nuestro inicio de sesión para poder almacenar los datos de usuario y contraseñas.


Documentación disponible:
https://docs.python.org/es/3.8/library/sqlite3.html