## SocialDataImporter

Tool for bulk import of users into social platforms and a kind of proove-of-concept on how to build a pluggable java stand alone application with the most up-to-date standard technologies.

Project leader: Heri Bender, Nena1, Zürich, Switzerland (heribender@web.de)

Start date: 05.11.2014

Technologies:
  - java 8 (incl. streams and lamdas)
  - Dependency Injection: spring-context 4.1.1.RELEASE
  - JPA (hibernate JPA 2.0)
  - Hibernate 4.2.8.Final
  - mySqlConnector 5.1.34
  - javax.mail 1.4.7 
  - apache commons-email 1.3.3
  - FTP: apache commons-net 3.3
  - SSH: com.jcraft 0.1.5.1
  - several apache commons libraries
  - log4j2 2.1 (incl. several bridges for redirecting log outputs from included libs which use elder log technologies to log4j2)
  - maven 3.1.1
  - JUnit4 4.11
  - PowerMock 1.5.6
  - spring-test 4.1.1.RELEASE
  - hsqldb 2.3.2
  - Spring Tool Suite 3.6.2.RELEASE

Web masters of social platform often have the need to import a bulk of new user data. Unfortunatly many platforms do not offer a convenient way to accomplish this.

The main tasks of doing such an import is very similar independant from platform to platform, although some details in collecting the data and deliver them in a suitable format to a particular platform may differ slightly.

I was in a situation where I need such a tool for importing several hundred new users to a closed user group (our group, the housing cooperative Nena1, runs an oxwall instance on a private web server). I am a professinal java programmer who likes to play with new technologies (this can hardly be done in my daily professional life where we have to maintain legacy applications). Instead of doing a quick and dirty hack only for my needs I decided to roll out a flexible tool based on the most up-to-data java and spring technologies.

The tool consist of following main modules:

- Input data collector
- Input data transformer
- Target importer
- User notification

Feel free to join! I am looking forward discussing architectural decisions.

