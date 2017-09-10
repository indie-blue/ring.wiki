
**Ring ORM now currently support Sqlite, Microsoft SQL Server, MySql, PostgreSQL**

```java
String url = "D:\\folder\\sqlconnection.xml";
OrmFactory.config(url);
```

sqlconnection.xml file example


Sqlite
```xml
<configuration>
    <database>
        <driver>org.sqlite.JDBC</driver>
        <url>jdbc:sqlite:D:\Documents\IT\Projects\Ring\Database\xyz.db</url>
    </database>
</configuration>
```


Microsoft SQL Server
```xml
<configuration>
    <database>
        <driver>com.microsoft.sqlserver.jdbc.SQLServerDriver</driver>
        <url>jdbc:sqlserver://localhost:1433;databaseName=xyz;user=abc;password=12345</url>
    </database>
</configuration>
```


MySql
```xml
<configuration>
    <database>
        <driver>com.mysql.cj.jdbc.Driver</driver>
        <url>jdbc:mysql://localhost:3306/xyz</url>
        <properties>
            <user>abc</user>
            <password>12345</password>
        </properties>
    </database>
</configuration>
```
