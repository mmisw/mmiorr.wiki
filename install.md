# MMI ORR installation instructions

Notes adapted from the [wiki page](https://github.com/mmisw/miscn/wiki/u2g-mmisw) describing a host migration of the system. CentOS was the target machine in that opportunity. Package installation commands may need to be changed to the corresponding install commands for the target OS. Not all details are provided here. You will likely need to see some of the files referenced here on the TAMU deployment to complete the steps. 

*Note*:  Also refer to this [log](https://github.com/mmisw/miscn/wiki/u2g-mmisw-log) for various adjustments done prior, during and post-migration for the TAMU instance.

## Base location

`/opt/MMI-ORR/` has been used in various deployments of the ORR as the base directory under which various kinds of files are stored. This location is configurable.

```shell
$ sudo mkdir /opt/MMI-ORR
$ sudo chown `whoami` /opt/MMI-ORR
$ mkdir /opt/MMI-ORR/code
$ mkdir /opt/MMI-ORR/Downloads/
```

## Basic pre-requisites

See [this wiki](install-prereq)


## MMI ORR software

```shell
$ cd /opt/MMI-ORR/code/
$ git clone https://github.com/mmisw/mmiorr.git
```

### Build Ont service

```shell
$ cd /opt/MMI-ORR/code/mmiorr/org.mmisw.ont
```

The master build properties are captured and described in `build.properties`.

For local customization create and edit a new file `local.build.properties`

The adjusted properties are typically:

```properties
appserver.host = http://mmisw.org
appserver.home = /opt/tomcat

portal.service.url = http://mmisw.org/orr

bioportal.rest.url       = http://localhost:8080/bioportal/rest
bioportal.jdbc.url       = jdbc:mysql://localhost:3306/bioportal
bioportal.jdbc.username  = bioportal_db_username
bioportal.jdbc.password  = bioportal_db_password

agraph.version  = 4.14
agraph.username = agraph_username
agraph.password = agraph_password
```

Some of the mentioned working directories need to exist :
```shell
$ sudo mkdir -p /opt/MMI-ORR/workspace/mmiregistry/agraph/ts
$ sudo mkdir -p /opt/MMI-ORR/workspace/bioportal/resources
$ sudo mkdir -p /opt/MMI-ORR/workspace/mmiregistry/preuploads/voc2rdf
$ sudo mkdir -p /opt/MMI-ORR/workspace/mmiregistry/internal
```

We're ready to build Ont, but the following is needed for the MySQL JDBC driver to be found at runtime: 
- Copy the driver library, `mysql-connector-java-5.1.6-bin.jar` from the BioPortal codebase to Tomcat's `lib/` directory
```shell
$ sudo cp -pi /opt/MMI-ORR/code/bioportal/1005/WebRoot/WEB-INF/lib/mysql-connector-java-5.1.6-bin.jar /opt/tomcat/lib/
```
- Restart tomcat


Now build and deploy `ont.war`:

```shell
$ ant war
$ sudo chown -R tomcat:tomcat /opt/MMI-ORR/workspace/mmiregistry
$ sudo cp  _generated/ont.war /opt/tomcat/webapps/
$ tail -f /opt/tomcat/logs/catalina.out
2015-11-17 21:06:10,827 INFO  [org.mmisw.ont.OntServlet] - MMI Ontology and Term URI Resolver. Version 2.5.4 (201511171913): initializing
...
2015-11-17 21:06:11,389 INFO  [org.mmisw.ont.OntServlet] - MMI Ontology and Term URI Resolver. Version 2.5.4 (201511171913): init complete.
```

For a basic tests open http://localhost:8080/ont 


### Other preparations

Enable workaround described at http://marinemetadata.org/mmiorrdeplmtech/log/log20110523a to avoid mysql connection problem:

Crontab:
```
0-59/5 * * * *  /home/uuuuu/bin/orr_heartbeat.sh
```

`orr_heartbeat.sh`:
```
# bioportal/rest/users:
TIME=`date`
CODE=`curl -s -w '%{http_code}' 'http://localhost/bioportal/rest/users' -o  /tmp/orr_bioportal_users.xml`
if [ "200" != "$CODE" ]; then
        echo "$TIME: error requesting bioportal/rest/users, code=$CODE";
fi
 
# ont?listall:
TIME=`date`
CODE=`curl -s -w '%{http_code}' 'http://localhost/ont?listall' -o  /tmp/orr_ont_listall.csv`
if [ "200" != "$CODE" ]; then
        echo "$TIME: error requesting ont?listall, code=$CODE";
fi
```



## ORR Portal

```shell
$ cd /opt/MMI-ORR/code/mmiorr/org.mmisw.orrportal
```

$ cp sample.build.properties build.properties
$ vi build.properties
```

Adjusted properties:
```properties
GWT_HOME = /opt/gwt-linux-1.5.2
appserver.home = /opt/tomcat
appserver.host = http://mmisw.tamucc.edu
ont.service.url = http://mmisw.tamucc.edu/ont
ontbrowser.service.url = -
orrportal.pre.uploads.dir = /opt/MMI-ORR/workspace/mmiregistry/preuploads/
orrportal.voc2rdf.dir = /opt/MMI-ORR/workspace/mmiregistry/preuploads/voc2rdf/
orrportal.preview.dir = /opt/MMI-ORR/workspace/mmiregistry/previews/
orrportal.resource.dir = /opt/MMI-ORR/workspace/mmiregistry/resources/
mail.usr = uuuu@gmail.com
mail.pw = xxxx
ga.uanumber = UA-16970585-1
```

*Note*:  Need to review the code to confirm, but I think you have to use a google email account (as indicated above) for the email-related functionality in the ORR.

```shell
$ sudo mkdir -p /opt/MMI-ORR/workspace/mmiregistry/previews
$ sudo mkdir -p /opt/MMI-ORR/workspace/mmiregistry/resources
$ sudo chown -R tomcat /opt/MMI-ORR/workspace
$ ant war
$ sudo cp _generated/orr.war /opt/tomcat/webapps/
```

Check `orr.log` and `catalina.out` (under `/opt/tomcat/logs/`` to confirm the installation went OK.