## Overview

Support for the SIRI v 1.3 api for real-time transit data, in the form of Plain Old Java Objects (POJOSs), primarily created for use on the Android platform.  Android doesn't support XML annotations such as those used in JAXB, and therefore for binding data objects (e.g., binding Siri classes to JSON input) POJOs are required.

## Where are these classes used?

This library is used in the [SiriRestClient mobile app](https://github.com/CUTR-at-USF/SiriRestClient/wiki), which is an open-source reference implementation Android app for interacting with the SIRI RESTful APIs to retrieve real-time transit data on Android devices.

## How were these classes generated?

The class files in this project were automatically generated from the SIRI XSD schemas, and then all xml annotations and imports for the java.xml namespace were removed, and all getValue()/setValue() methods were replaced with fromString()/toString() methods. Also, all NaturalLanguageString objects were replaced with normal String values.

## How do I get more info on this project?

See the SiriRestClient Android app ["JSON and XML Parsing Dependencies" wiki page](https://github.com/CUTR-at-USF/SiriRestClient/wiki/JSON-and-XML-Parsing-Dependencies) for a lengthy discussion of why this project was created.