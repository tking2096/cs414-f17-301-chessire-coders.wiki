The server uses the [HikariCP](https://github.com/brettwooldridge/HikariCP) connection provider, which supports a variety of DBMS's. You will need to do a number of things to get your desired DBMS working.

1. You will need to add a Maven dependency for the desired JDBC driver jar.
2. You will need to modify the `production.properties` to use the correct the correct driver. Edit the `dataSourceClassName` property in the file and set it to the name of the driver class. A number of supported class names are given on the HikariCP GitHib README.md
3. You'll then need to install and run you're desired DBMS (you're own your own for this)
4. Now you'll need to set up the schema. You can modify the script in `docker/postgres/docker-entrypoint-initdb.d` so that it supports your selected DBMS's supported syntax.
5. Change the JDBC URL in the properties file to point to your server, and change the user name and password to your desired values.

See [Running the server](https://github.com/tking2096/cs414-f17-301-chessire-coders/wiki/Run:-Server)