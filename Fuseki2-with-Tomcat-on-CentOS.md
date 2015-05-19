Tomcat Installation on CentOS 6
-------------------------------

* Download the tomcat 7 distribution file and unpack it (e.g., as `/opt/tomcat`).
* Let CATALINA_HOME env var point to this directory, and make sure that JAVA_HOME is defined.
* Create linux user for tomcat.
* Make $CATALINA_HOME subdirectories
...* webapps
...* logs
...* work
...* temp
...writeable and $CATALINA_HOME/conf readable by this user.
* More detailed instructions and an example of a `/etc/init.d/tomcat` file [here](http://www.server-world.info/en/note?os=CentOS_6&p=tomcat7).

*Fuseki2 requires at least tomcat 7, so the description below does not work (server error 500). A tomcat7 rpm seems [not available](http://serverfault.com/questions/581353/no-tomcat7-package-for-rhel-6).*

CentOS 6.6 comes with Tomcat 6.0.24, which requires Java (Oracle or OpenJDK, v1.7 is fine)

```
yum install tomcat6 tomcat6-admin-webapps

```

Different from tarball download version, the installation is [FHS](http://www.pathname.com/fhs/)-compatible:

* Start/Stop: `/etc/init.d/tomcat6`
* Config: `/etc/tomcat6/*` and `/etc/sysconfig/tomcat6`
* Logs: `/var/log/tomcat6`
* Webapps: `/var/lib/tomcat6/webapps`

Tomcat Basic Configuration
--------------------------

* Add a role "manager-gui" and an user with that role in `tomcat-users.xml`

It should be possible to invoke

http://example.org:8080/manager/html

with the GUI manager application.

Fuseki2 Deployment
------------------

* Create a directory for FUSEKI_BASE (defaults to `/etc/fuseki`) on the host with write permissions for the tomcat user
* Optionally, unset FUSEKI_HOME environment variable - does not apply to war deployments
* Extract `fuseki.war` from the distribution zip file
* Upload/deploy it in the manager app via "WAR file to deploy"
* In `FUSEKI_BASE/shiro.ini`, enable access (remove restriction to localhost)
