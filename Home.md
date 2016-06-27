**Welcome to the sll-rtjp.codeserveradapter wiki!**

### Source:
Source for codeserver data is fetched from http://codeserver.sll.se/

### FTP job:
Via a FTP job files are fetched every night both in Test server and Production server

Following files are fetched:
* MEK.xml
* AVD-REL
* SAMVERKS.xml
* UPPDRAGSTYP.xml
* FORETAG.xml
* Vardservice.xml
* VardserviceTyp.xml

### Filtering of in-data:
Codeserver in-data files are read and data (elements) in the xml files that have valid dates greater than or equals to today are saved in the cache and rest is ignored (valid to attribute on the xml elements).

### SOAPUI project
SOAP UI tests are placed just beside the code, https://github.com/SLL-RTP/sll-rtjp.codeserveradapter

### Mule App
Application can be run on a normal web-server like the tomcat or there is a specific module to run the application on a Mule server. See /codeserveradapter





