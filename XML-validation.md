# Schema languages for XML

[Great article about XML schemas](http://www.kosek.cz/xml/schema)
written by [JiÅ™Ã­ Kosek](http://xmlguru.cz/)
(Czech only)

## DTD

* [Wikipedia](http://en.wikipedia.org/wiki/Document_Type_Definition)

* (+) [Supported](http://www.xmlsoft.org/html/libxml-valid.html) in Libxml2
* (+) [Supported](http://lxml.de/validation.html) in lxml
* (+) [Supported](http://xmlsoft.org/xmllint.html) in xmllint
* (+) Quite simple
* (-) No way to define datatypes
* (-) Do not support namespaces

## W3C XML Schema (WXS)

* [Homepage](http://www.w3.org/TR/xmlschema-0/)
* [Wikipedia](http://en.wikipedia.org/wiki/XML_Schema_%28W3C%29)

* (+) [Supported](http://wiki.njh.eu/XML-Schema_validation_with_libxml2) in Libxml2
* (+) [Supported](http://lxml.de/validation.html) in lxml
* (+) [Supported](http://xmlsoft.org/xmllint.html) in xmllint
* (+) Supports datatypes
* (+) Supports XML namespaces
* (+) Supports unordered content

## RELAX NG

* [Homepage](http://relaxng.org/)
* [Wikipedia](http://en.wikipedia.org/wiki/RELAX_NG)

* (+) [Supported](http://www.xmlsoft.org/html/libxml-relaxng.html) in Libxml2
* (+) [Supported](http://lxml.de/validation.html) in lxml
* (+) [Supported](http://xmlsoft.org/xmllint.html) in xmllint
* (+) Simpler (less verbose syntax) than XML Schema
* (+) Could be written in XML or [compact syntax](https://www.oasis-open.org/committees/relax-ng/compact-20021121.html#d0e74)
* (+) Supports datatypes
* (+) Supports XML namespaces
* (+) Supports unordered content
* (+) Supports of [list](http://relaxng.org/tutorial-20011203.html#IDAK0YR)
* (+) Supports context-sensitive content models (e.g. sub-elements based on attr in parent element)
* (-) No simple way to define an exact number of repetition of elements

## Schematron

**Note:** Schematron is a rule-based validation language.

* [Homepage](http://www.schematron.com/)
* [Wikipedia](http://en.wikipedia.org/wiki/Schematron)

* (+) [Supported](http://www.xmlsoft.org/html/libxml-schematron.html) in Libxml2
* (+) [Supported](http://lxml.de/validation.html) in lxml
* (-) [Unsupported](https://mail.gnome.org/archives/xml/2005-May/msg00071.html) in xmllint
* (+) Schematron validation could be done by any XSLT processor - 
      There is an [XSLT style](http://www.schematron.com/implementation.html),
      which transform a schematron scheme
      to another XSLT style. This output style is then used for
      validation of XML document (The XML document is transformed by
      this style to ouptut document which contain list of validation
      errors) <- This is pretty cool, right?
* (+) Could be inserted into WXS and Relax NG schemas.
* (+) Could validate values from an XML document agains values
      from any other XML document.

## Comparsion

* [Wikipedia: XML schema languages](http://en.wikipedia.org/wiki/XML_Schema_Language_comparison)
* [XML.com: Comparing XML Schema Languages](http://www.xml.com/lpt/a/884)

## External tools for validation

* [Xmllint](http://xmlsoft.org/xmllint.html)
* [Jing](http://www.thaiopensource.com/relaxng/jing.html) - A Relax NG validator in Java
* [XMLStarlet](http://xmlstar.sourceforge.net/) - Command Line XML Toolkit
* [Xerces](http://xerces.apache.org/xerces-c/)