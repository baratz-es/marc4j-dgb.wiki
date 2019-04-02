# Mission

The goal of MARC4J is to provide an easy to use Application Programming Interface (API) for working with MARC records in Java.

MARC stands for MAchine Readable Cataloguing and is a widely used exchange format for bibliographic data.

MARC4J can be considered a parser with SAX and DOM like interfaces for MARC.
# Background

The MARC4J project started as James (Java MARC events), but since there is already an open source project called James, the project is renamed to MARC4J to avoid confusion in open source communities.
# Features

The MARC4J library includes:

* an easy to use event-based interface that can handle large record sets (inspired by SAX);
* a MARC record object model (like DOM for XML) including the possibility to marshal record objects to tape format (ISO 2709);
* support for conversions from ANSEL to UCS/Unicode and back;
* vendor neutral XML support through JAXP and SAX2, a high performance XML interface;
* support for conversions between MARC and MARCXML, the MARC XML exchange format recently published by the Library of Congress;
* a build-in pipeline model to preprocess or postprocess MARCXML using any XSLT processor that supports the JAXP interface;
* validation against W3C XML Schema's using a JAXP 1.2 compliant parser;
* tightly integrated with the JAXP and SAX2 interfaces;
* easy to integrate with other XML interfaces like DOM, JDOM or DOM4J;
* Javadoc documentation;
* a basic tutorial covering most features.

Using MARC4J it is easy to write any kind of Java application or servlet that involves MARC or MARCXML data. MARC4J provides SAX2 consumers and producers for conversions between MARC and MARCXML, including support for character conversions between MARC-8 and UCS/Unicode environments. Together with the SAX2 interface it is possible to write robust MARC to XML conversion programs simply by implementing the methods in the MarcHandler interface. The MARC record object model can be used to convert XML back to MARC tape format. The record object model is also suitable for in-memory editing of MARC records, just as DOM is used for XML editing purposes. The MARC4J library can also be used for reporting purposes, to import MARC records into databases, or to provide transformations between different MARC formats.

# Documentation

* [A basic tutorial](https://github.com/Digibis/marc4j-dgb/wiki/Tutorial)

# About MARC

MARC stands for MAchine-Readable Cataloguing. The MARC format is a popular exchange format for bibliographic records. The structure of a MARC record is defined in the ISO 2709:1996 (Format for Information Exchange) standard (or ANSI/NISO Z39.2-1994, available online from NISO). The MARC4J API is not a full implementation of the ISO 2709:1996 standard. The standard is implemented as it is used in the MARC formats.

The most popular MARC formats are MARC21 and UNIMARC. The MARC21 format is maintained by the Library of Congress. If you're not familiar with MARC21, you might want to read Understanding MARC Bibliographic, "a brief description and tutorial" on the standard. For more information on the MARC21 format, visit the MARC formats home page at the Library of Congress Web site. For more information about UNIMARC visit UBCIM (IFLA Universal Bibliographic Control and International MARC Core Programme).
# Related resources

* Format for Information Exchange
* [MARC21](http://www.loc.gov/marc/)
* UNIMARC
* [MARCXML](http://www.loc.gov/standards/marcxml/)
* [SAX2](http://www.saxproject.org/)
* [JAXP](https://docs.oracle.com/javase/tutorial/jaxp/index.html)

