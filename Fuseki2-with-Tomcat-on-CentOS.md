CentOS 7
--------

## Tomcat Installation on CentOS 7

CentOS 7.x comes with Tomcat 7.0.54, which works with OpenJDK 1.8.0_65 or Oracle Java. Java 8 is required from Fuseki v2.3.0 onward.

    yum install tomcat tomcat-admin-webapps tomcat

Different from tarball download version, the installation is [FHS](http://www.pathname.com/fhs/)-compatible:

* Start/Stop: `tomcat.service`
* Config: `/etc/tomcat/*` and `/etc/sysconfig/tomcat`
* Logs: `/var/log/tomcat`
* Webapps: `/var/lib/tomcat/webapps`


# Tomcat Basic Configuration

* Add an user with admin roles in `/etc/tomcat/tomcat-users.xml`

It should then be possible to invoke

    http://example.org:8080/manager

with the GUI manager application.


# Fuseki2 Deployment

* Create a directory for FUSEKI_BASE (defaults to `/etc/fuseki`) on the host with write permissions for the tomcat user, e.g.
    chown -R :tomcat /etc/fuseki
    chmod -R g+w /etc/fuseki
* At least for the read/write services, make tdb and tdb_lucene directories writable by the tomcat user, e.g.
    chown -R :tomcat ./*/*/tdb*
    chmod -R g+w ./*/*/tdb*
* Optionally, unset FUSEKI_HOME environment variable - does not apply to war deployments
* Extract `fuseki.war` from the distribution zip file
* Upload/deploy it in the manager app via "WAR file to deploy", or copy it to the webapps directory indicated above
* In `$FUSEKI_BASE/shiro.ini`, enable access (remove restriction to localhost)
* Start Fuseki via the start button in the manager application. If something goes wrong with startup, details are in `/var/log/tomcat/localhost.JJJJ-MM-DD.log`.
* Normally,

http://example.org:8080/fuseki

should come up with an overview page over defined datasets.


CentOS 5/6
----------

## Tomcat Installation on CentOS 5/6

*outdated*

Fuseki2 requires at least java 7 and tomcat 7, so the Redhat/CentOS tomcat6 package does not work (server error 500). A tomcat7 rpm seems [not available](http://serverfault.com/questions/581353/no-tomcat7-package-for-rhel-6). Therefore:

* Download the tomcat 7 distribution file and unpack it (e.g., as `/opt/tomcat`).
* Let CATALINA_HOME env var point to this directory, and make sure that JAVA_HOME is defined.
* Create linux user for tomcat.
* Make $CATALINA_HOME subdirectories
  * webapps
  * logs
  * work
  * temp
* ... writeable and $CATALINA_HOME/conf readable by this user.
* More detailed instructions and an example of a `/etc/init.d/tomcat` file [here](http://www.server-world.info/en/note?os=CentOS_6&p=tomcat7).


## Tomcat Basic Configuration

* Add a role "manager-gui" and an user with that role in `tomcat-users.xml`

It should be possible to invoke

http://example.org:8080/manager/html

with the GUI manager application.


## Ruby Installation on CentOS 5

Fuseki's s-put procedures require Ruby. CentOS 5 comes with Ruby 1.8.5. This results in errors 
(e.g., /opt/fuseki/s-put:124: undefined method `start_with?' for "s-put":String (NoMethodError)).

Current Ruby (2.2.2) does not compile smoothly, so I used (somehow arbitrarily) ruby-1.9.2-p290.tar.gz.
```
  ./configure --prefix=/opt/ruby192
  make
  make test
  make install
```
For CentOS 6, a rpm package [seems available](http://wiki.centos.org/AdditionalResources/Repositories/SCL).

Weblinks
--------

* [Fuseki2](http://jena.apache.org/documentation/fuseki2/)
* [SPARQL Over HTTP](http://jena.apache.org/documentation/serving_data/soh.html) 
* [Install Fuseki Jena Text](https://github.com/NatLibFi/Skosmos/wiki/InstallFusekiJenaText)
* [Fuseki Tuning (with Jetty)](https://github.com/NatLibFi/Skosmos/wiki/FusekiTuning)
