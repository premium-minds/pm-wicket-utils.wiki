# Welcome to the pm-wicket-utils wiki

`pm-wicket-utils` is a library with Wicket components, behaviours and some other stuff and this wiki describes each in detail.

## Packages
* [com.premiumminds.webapp.wicket]
* [com.premiumminds.webapp.wicket.behaviours]
* [com.premiumminds.webapp.wicket.bootstrap]
* [com.premiumminds.webapp.wicket.datepicker]
* [com.premiumminds.webapp.wicket.drawer]
* [com.premiumminds.webapp.wicket.persistence]
* [com.premiumminds.webapp.wicket.repeaters]
* [com.premiumminds.webapp.wicket.testing]
* [com.premiumminds.webapp.wicket.validators]

## Components
* [com.premiumminds.webapp.wicket.repeaters.AjaxListSetView](AjaxListSetView)
* [com.premiumminds.webapp.wicket.validators.PortugueseNIFValidator](PortugueseNIFValidator)

## Documentation (SNAPSHOT)
- [Javadoc](http://premium-minds.github.io/pm-wicket-utils/apidocs/)

## Using SNAPSHOT version
Add the following maven dependency to your project `pom.xml`:

```xml
<dependency>
   <groupId>com.premiumminds</groupId>
   <artifactId>pm-wicket-utils</artifactId>
   <version>2.6-SNAPSHOT</version>
</dependency>
```
and you need to add this, as well:
```xml
<repositories>
  <repository>
     <id>premiumminds-nexus-snapshots</id>
     <name>premiumminds-nexus-snapshots</name>
     <url>https://oss.sonatype.org/content/repositories/snapshots </url>
     <snapshots>
        <enabled>true</enabled>
     </snapshots>
   </repository>
</repositories>
```
