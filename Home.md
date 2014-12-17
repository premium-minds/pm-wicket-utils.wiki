# Welcome to the pm-wicket-utils wiki

`pm-wicket-utils` is a library with Wicket components, behaviours and some other stuff and this wiki describes each in detail.

## Packages
* [com.premiumminds.webapp.wicket](Top Package)
* [com.premiumminds.webapp.wicket.behaviours](Behaviours Package)
* [com.premiumminds.webapp.wicket.bootstrap](Bootstrap Package)
* [com.premiumminds.webapp.wicket.datepicker](Datepicker Package)
* [com.premiumminds.webapp.wicket.drawer](Drawer Package)
* [com.premiumminds.webapp.wicket.persistence](Persistence Package)
* [com.premiumminds.webapp.wicket.repeaters](Repeaters Package)
* [com.premiumminds.webapp.wicket.testing](Testing Package)
* [com.premiumminds.webapp.wicket.validators](Validators Package)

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
