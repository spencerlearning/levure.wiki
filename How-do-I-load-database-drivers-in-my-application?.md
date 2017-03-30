Although LiveCode automatically enables all database drivers in the development environment, when you build application distributions you need to include and load the drivers if you use a database.

*** IMPORTANT:*** You do not follow this procedure for iOS and Android platforms. On mobile platforms you enable the database driver for your distribution builds in the LiveCode Stan

LiveCode has drivers for these databases:

* SqLite
* MySQL
* PostgreSQL
* Oracle
* ODBC

## SQLite Example

To create a Levure helper that will load a SQLite database driver for your application at startup, follow these steps:


