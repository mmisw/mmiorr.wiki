# MMI ORR installation instructions

**NOTE:** These instructions are being updated/simplified as we make progress on [#351](https://github.com/mmisw/mmiorr/issues/351) and [#353](https://github.com/mmisw/mmiorr/issues/353). Feedback welcome.

Notes initially adapted from the [wiki page](https://github.com/mmisw/miscn/wiki/u2g-mmisw) describing a host migration of the system. CentOS was the target machine in that opportunity. Package installation commands may need to be changed to the corresponding install commands for the target OS. Not all details are provided here. You will likely need to see some of the files referenced here on the TAMU deployment to complete the steps. 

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

See [this wiki](install-prereq) for installation instructions for the basic components: apache, JDK 7, Apache HTTP server, Apache Tomcat, AllegroGraph server, MySQL, and the BioPortal core (v1005!).

## MMI ORR software

```shell
$ cd /opt/MMI-ORR/code/
$ git clone https://github.com/mmisw/mmiorr.git
```

### Ont service

```shell
$ cd /opt/MMI-ORR/code/mmiorr/org.mmisw.ont
```

#### Build

The master build properties are captured and described in `build.properties`.

For local customization create and edit a new file `local.build.properties`. Only the properties to be overwritten or that are required but with no default value need to be indicated here.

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

The following is needed for the MySQL JDBC driver to be found at runtime: 
- Copy the driver library, `mysql-connector-java-5.1.6-bin.jar` from the BioPortal codebase to Tomcat's `lib/` directory
```shell
$ sudo cp -pi /opt/MMI-ORR/code/bioportal/1005/WebRoot/WEB-INF/lib/mysql-connector-java-5.1.6-bin.jar /opt/tomcat/lib/
```
- Restart tomcat 
```shell
$ ls -l /etc/init.d/tomcat          # see if tomcat has execution bit set
$ sudo chmod +x /etc/init.d/tomcat  # if not, set the execution bit
# sudo service tomcat start     
```

- Now build and deploy `ont.war`:

Note we're still in `/opt/MMI-ORR/code/mmiorr/org.mmisw.ont`). If you haven't done the Allegrograph installation from the basic pre-requisites wiki, you need to do so before executing this section.

```shell
$ ant war
$ sudo chown -R tomcat:tomcat /opt/MMI-ORR/workspace/mmiregistry
$ sudo cp  _generated/ont.war /opt/tomcat/webapps/
$ tail -f -10 /opt/tomcat/logs/catalina.out
...
2015-11-17 21:06:11,389 INFO  [org.mmisw.ont.OntServlet] - MMI Ontology and Term URI Resolver. Version 2.5.4 (201511171913): init complete.
```

For a basic test open the ont page at http://localhost:8080/ont (or use `curl http://localhost:8080/ont`)

### ORR Portal

```shell
$ cd /opt/MMI-ORR/code/mmiorr/org.mmisw.orrportal
```

#### Google Web Toolkit (GWT)

The ORR Portal application requires GWT 1.5.2:

```shell
$ cd /opt/MMI-ORR/Downloads/
$ wget http://google-web-toolkit.googlecode.com/files/gwt-linux-1.5.2.tar.bz2
$ bunzip2 gwt-linux-1.5.2.tar.bz2
$ cd /opt/MMI-ORR/
$ tar xf /opt/MMI-ORR/Downloads/gwt-linux-1.5.2.tar
```
GWT gets installed in `/opt/MMI-ORR/gwt-linux-1.5.2`.


#### Build

The master build properties are captured and described in `build.properties`.

For local customization create and edit a new file `local.build.properties`. Only the properties to be overwritten or that are required but with no default value need to be indicated here.

The adjusted build properties are typically only the following:

```properties
# the "home" of your Google Web Toolkit installation
GWT_HOME = /opt/MMI-ORR/gwt-linux-1.5.2

# Where the application server is installed:
appserver.home = /opt/tomcat

# Google Analytics UA number:
# If defined, analytics tracking is handled.
ga.uanumber = UA-xxxxxxx-x

```

At this point we can build the WAR file:
```shell
$ ant
```
this generates `_generated/orr.war`.

Do not deploy it yet as there's some runtime configuration to be specified.

#### Runtime configuration

Make a copy of `template.mmiorr.conf` as `mmiorr.conf` for your local runtime configuration.

`mmiorr.conf` will look like the following (only properties likely to be adjusted are shown):


```properties
## --------------------------------------------------------------------------------------------------
## (Required) URL of the MMI Ont service
ont.service.url = "http://mmisw.org/ont"

## --------------------------------------------------------------------------------------------------
## (Required) ORR workspace directory:
## Be sure your application server has full read-write access under this directory
workspace = "/opt/MMI-ORR/workspace/mmiregistry"

## --------------------------------------------------------------------------------------------------
## (Required) email related information used for user account management and notifications.
email {
  ## account used for sending emails. It needs to be a google account.
  account {
    username = "...@gmail.com"
    password = "..."
  }

  ## info used to compose emails (when user resets password; notifications about registrations):
  from    = "MMI-ORR <techlead@marinemetadata.org>"
  replyTo = "techlead@marinemetadata.org"
}

## (Optional) notification settings
notify {
  ## (Optional) File with list of email addresses (one per line) to be notified of registrations.
  ## If given, this file is read every time a notification is to be sent.
  #recipientsFilename = "/absolute/path/to/file"
}

## --------------------------------------------------------------------------------------------------
## (Required) URL of SPARQL endpoint (used for the advanced search UI):
sparql.endpoint = "http://mmisw.org/sparql"

# --------------------------------------------------------------------------------------------------
## (Opt) Branding options
branding {
  ## logo: location of image shown in the upper left corner of the page.
  #logo = "/absolute/path/to/my/logo.png"

  ## string used in page's <title> and some other places
  #app.title = "my ontology registry"

  ## "Terms of Use" link.
  ## Only has effect (with omission in the UI if undefined) if the logo is also overwritten.
  #tou.url = "http://example.net/tou"
}
```

The location of this runtime configuration file needs to be `/etc/mmiorr.conf`.

*Hint*: keep the file under `/opt/MMI-ORR/code/mmiorr/org.mmisw.orrportal/` and use a symlink from `/etc/mmiorr.conf`.

Now we can deploy the ORR:
```
$ sudo cp _generated/orr.war /opt/tomcat/webapps/
```

Check `catalina.out` (under `/opt/tomcat/logs/`` to confirm the installation went OK:

```
$ tail -F /opt/tomcat/logs/catalina.out
...
2015-11-29 10:24:55,933 INFO  [org.mmisw.orrportal.gwt.server.OrrServiceImpl] - initializing ORR Portal...
2015-11-29 10:24:56,039 INFO  [org.mmisw.orrportal.gwt.server.OrrConfig] - Loading configuration from /etc/mmiorr.conf
2015-11-29 10:24:56,187 INFO  [org.mmisw.orrportal.gwt.server.OrrConfig] - Loaded OrrConfig: OrrConfig{
  ontServiceUrl      = http://mmisw.org/ont
  workspaceDir       = /opt/MMI-ORR/workspace/mmiregistry
  preUploadsDir      = /opt/MMI-ORR/workspace/mmiregistry/ontmd/preuploads
  voc2rdfDir         = /opt/MMI-ORR/workspace/mmiregistry/ontmd/preuploads/voc2rdf
  previewDir         = /opt/MMI-ORR/workspace/mmiregistry/ontmd/previews
  emailUsername      = mmi.mmiorr@gmail.com
  emailFrom          = MMI-ORR <techlead@marinemetadata.org>
  emailReplyTo       = techlead@marinemetadata.org
  notifyEmailsFilename = /etc/mmiorr/notifyemails
  sparqlEndpoint     = http://mmisw.org/sparql
  brandingLogo       = null
  brandingAppTitle   = null
  brandingTouUrl     = http://marinemetadata.org/orr/tou
  resourceTypeClass  = http://mmisw.org/ont/mmi/resourcetype/ResourceType
  authorityClass     = http://mmisw.org/ont/mmi/authority/Authority}
...
```


### Other preparations

Enable workaround described at http://marinemetadata.org/mmiorrdeplmtech/log/log20110523a to avoid mysql connection problem:

Crontab:
```
0-59/5 * * * *  /home/uuuuu/bin/orr_heartbeat.sh
```

`orr_heartbeat.sh`:

```shell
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