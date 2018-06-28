Please refer to [Github Releases](https://github.com/baidu/openrasp/releases) and grab the appropriate package first. 

### Tomcat, JBoss or Resin

Extract the archive and execute the following command in terminal:

```
java -jar rasp-2018-*/RaspInstall.jar -instasll /path/to/app_home
```

The automatic installer should work under most cases, please submit a ISSUE if it doesn't.

### Jetty, SpringBoot or other Java servers

Extract the archive and move the `rasp-2018-XXXX/rasp` folder somewhere you like, e.g `/opt/spring-boot/rasp`. Then adjust your startup parameters like the following:

```
java -javaagent:"/opt/spring-boot/rasp/rasp.jar" \
  -Dlog4j.rasp.configuration="file:///opt/spring-boot/rasp/conf/rasp-log4j.xml" \
  -jar springboot.jar
```

### PHP application servers

Extract the archive and execute the following commands:

```
php rasp-php-20180320/install.php -d /opt/rasp
```

The automatic installer should work under most cases, please submit a ISSUE if it doesn't.