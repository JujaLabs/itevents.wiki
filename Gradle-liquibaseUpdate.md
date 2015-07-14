Для LiquibaseUpdate потрібені параметри:
* driver
* url
* changeLogFile
* username
* password

LiquibaseUpdate **за замовчанням** бере параметри із **liquibase.properties**

Є можливість передачі деяких параметрів череж ключі

Наприклад:

`gradle liquibaseUpdate -Pusername=postgres -Ppassword=f4w62ujg1 -Purl=jdbc:postgresql://localhost:5430/test`