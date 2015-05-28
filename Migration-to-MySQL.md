Change to MySQL described [here](https://wiki.hybris.com/display/release5/MySQL)

1. Download and install MySQL server.
1. Create database, user and access right with follow commands:

    ``` sql
    CREATE DATABASE hybris;
    CREATE USER 'hybris_usr'@'localhost' IDENTIFIED BY 'hybris_pass';
    GRANT ALL ON hybris.* TO 'hybris_usr'@'localhost';
    ```
1. Set `innodb_flush_log_at_trx_commit` property to `0` and restart mySql server. You can do it via MySQL Workbench or configuration filr  in `*.ini` file. Read MySQL docs for more details.
1. Change `${hybrishome}/bin/platform/project.properties` file:
  * Comment lines with hsqldb drivers:

    ```
    #hsqldb.usecachedtables=true
    #db.url=jdbc:hsqldb:file:${HYBRIS_DATA_DIR}/hsqldb/mydb;shutdown=true;hsqldb.cache_rows=100000;hsqldb.cache_size=#20000;hsqldb.write_delay_millis=1000;hsqldb.inc_backup=true;hsqldb.defrag_limit=2;hsqldb.nio_data_file=false
    #db.driver=org.hsqldb.jdbcDriver
    #db.username=sa
    #db.password=
    #db.tableprefix=
    #hsqldb.usecachedtables=true
    ```
  * Un comment or add lines with mysql settings:

    ```
    db.url=jdbc:mysql://localhost:3306/hybris?useConfigs=maxPerformance&characterEncoding=utf8
    db.driver=com.mysql.jdbc.Driver
    db.username=hybris_usr
    db.password=hybris_pass
    db.tableprefix=
    mysql.optional.tabledefs=CHARSET=utf8 COLLATE=utf8_bin
    mysql.tabletype=InnoDB
    # MySQL DATETIME handling
    #   from MySQL 5.6.4 -> mysql.allow.fractional.seconds=true
    #   before MySQL 5.6.4 -> mysql.allow.fractional.seconds=false (or omit the property)
    #
    mysql.allow.fractional.seconds=true
    ```
1. [Download connector file](https://github.com/sanabramov/prototype/blob/master/utils/mysql/mysql-connector-java-5.1.35-bin.jar?raw=true) and put it to `${HYBRIS_BIN_DIR}/platform/lib/dbdriver`.
1. Restart hybris and make initialize via [HAC](http://localhost:9001/login.jsp) web page or ant initializer or import [database dump](https://github.com/sanabramov/prototype/blob/master/utils/mysql/hybris_dump_mysql_5.5.42.zip?raw=true)

**Note:** there is trouble with initialize on Begin synchronizing Content Catalog [apparel-uk] step  
in log cyclic error like  
`ERROR [SyncWorker<0000005Z 7 of 8>] (0000005Z) [AbstractItemCopyContext] found duplicate counterpart item for 8796094104640: got 8796101641280 and found 8796101968960 - ignoring second match`