This application serves as a way to convert log4j configuration file type from .xml to .properties and vice versa.  It is written in java and uses Java API for XML Processing (JAXP) which is for processing XML data. The application and works by invoking it by command line terminal.

**Log4j**  
It is a simple and flexible logging framework. Logging equips the developer with detailed context for application failures. With log4j it is possible to enable logging at runtime without modifying the application binary.   The log4j package is designed so that these statements can remain in shipped code without incurring a heavy performance cost. It was originally written by Ceki Gülcü and is now a project of the Apache Software Foundation.
There are three ways to configure log4j: with a properties file, with an XML file and through Java code.   Within either you can define three main components: Loggers, Appenders and Layouts. These three types of components work together to enable developers to log messages according to message type and level, and to control at runtime how these messages are formatted and where they are reported.  
The log4j.properties file is a log4j configuration file which keeps properties in key-value pairs, whereas log4j.xml keeps properties in nodes organised in tree-structure.

**How it works**  
* First, user is asked for file to be converted, which is in turn checked if is valid file type (either .properties or .xml). If the input file type is .xml, validity check using log4j.dtd is then performed. 
* The application then loads the properties or xml file into memory as either org.w3c.dom.Document or java.util.Properties. 
* Next, we use properties or xml parser, for properties we load the file into property object, for xml we load it into document object. 
* Lastly, the output file of opposite type is created based on the user input file.