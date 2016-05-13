This application serves as a way to convert log4j configuration file type from .xml to .properties and vice versa.
It is written in java and uses Java API for XML Processing (JAXP). The application is invoked using a command line terminal.

**Log4j**  
It is a simple and flexible logging framework. Logging equips the developer with detailed context for application failures. With log4j it is possible to enable logging at runtime without modifying the application binary.
The log4j package is designed so that these statements can remain in shipped code without incurring a heavy performance cost. It was originally written by Ceki Gülcü and is now a project of the Apache Software Foundation.

There are three ways to configure log4j: 
* with a properties file
* with an XML file
* through Java code.   

Using either one of them you can define three main components: Loggers, Appenders and Layouts. These components work together to allow developers to log messages according to message type and level, choose how they're formatted and where they're reported to while a program is running. The log4j.properties file is a log4j configuration file which keeps properties in key-value pairs, whereas log4j.xml keeps properties in nodes organised in tree-structure.

**How it works**  
* First, user is asked for input and output files. Output file is optional and if not specified, the application will create one. The input file is checked for valid file type (in this case properties or xml file).
* The app then loads the properties or xml file into memory as either org.w3c.dom.Document or java.util.Properties. 
* Depending on the file type, the app chooses either properties or xml parser. If the input file is xml document, it is validated using a template and then converted to properties file. If the input file is a properties file, it is converted to xml structure and then validated using the same template.
* Lastly, the converted content is saved to an output file either specified by the user or created by the app.