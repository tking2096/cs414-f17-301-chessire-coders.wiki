## Using the H2 DBMS

To use H2 as the DBMS, all you need to do is modify the `production.properties` a bit. The H2 JDBC jar is already included in the servers Maven dependencies.

It should look something like the following:
```
server.listenPort=9898

dataSourceClassName=org.h2.jdbcx.JdbcDataSource
dataSource.url=jdbc:h2:file:server/src/test/resources/h2/test.db;AUTO_SERVER=TRUE;DATABASE_TO_UPPER=FALSE;DB_CLOSE_ON_EXIT=FALSE;INIT=RUNSCRIPT FROM 'server/src/test/resources/h2/schema.sql'
dataSource.user=jungle
dataSource.password=45v*b1*kGZPo5TR%D!9@caL0%rIjjpBZ
```

To run the server see [Running the server](https://github.com/tking2096/cs414-f17-301-chessire-coders/wiki/Run:-Server)