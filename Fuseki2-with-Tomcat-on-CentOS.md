Fuseki2 with Tomcat on CentOS
=============================

Installation
------------

CentOS 6.6 comes with Tomcat 6.0.24, which requires Java (Oracle or OpenJDK, v1.7 is fine)

```
yum install tomcat6 tomcat6-admin-webapps

```

Different from tarball download version, the installation is FHS-compatible:

* Start/Stop: `/etc/init.d/tomcat6`
* Config: `/etc/tomcat6/*` and `/etc/sysconfig/tomcat6`
* Logs: `/var/log/tomcat6`


