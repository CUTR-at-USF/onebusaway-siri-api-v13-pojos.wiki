## Overview

The classes in this project provide support for interacting with the SIRI v 1.3 api for real-time transit data, in the form of Plain Old Java Objects (POJOSs), primarily created for use on the Android platform.  Android doesn't support XML annotations such as those used in JAXB, and therefore for binding JSON or XML data to Siri Java objects POJOs are required.

## Where are these classes used?

This library is used in the [SiriRestClient mobile app](https://github.com/CUTR-at-USF/SiriRestClient/wiki), which is an open-source reference implementation Android app for interacting with the SIRI RESTful APIs (such as the [Metropolitan Transportation Authority (MTA) Bus Time API](http://bustime.mta.info/wiki/Developers/Index), based on the [OneBusAway open-source project](https://github.com/OneBusAway/onebusaway-application-modules/wiki)) to retrieve real-time transit data on Android devices.  

This library can be used by any Android app that wants to interact with a SIRI RESTful APIs to retrieve real-time transit data.

## How were these classes generated?

The class files in this project were automatically generated from the SIRI XSD schemas, and then all xml annotations and imports for the java.xml namespace were removed, and all getValue()/setValue() methods were replaced with fromString()/toString() methods. Also, all NaturalLanguageString objects were replaced with normal String values.

## How do I get more info on this project?

See the SiriRestClient Android app ["JSON and XML Parsing Dependencies" wiki page](https://github.com/CUTR-at-USF/SiriRestClient/wiki/JSON-and-XML-Parsing-Dependencies) for a lengthy discussion of why this project was created.