## Rest Config

When you create a set of test cases for a project, there are some things that will be the same across. You can specify these in the configuration fixture Rest Config, which is a table table.

Configuration Item|Meaning|Value if not specified
--|--|--
ContentTypeMapping|See description below|application/xml: xml<br/>application/json: json<br/>default: json
DefaultAccept|Default Accept header|application/xml,application/json;q=0.9,*/*;q=0.8
DefaultContentType|Default content type for the request|application/json
DefaultUserAgent|User agent that the fixture identifies itself as|FitNesseRest
DefaultXmlNameSpaceKey|see description below|Atom
Encoding|Content encoding|iso-8859-1
Headers|Additional request headers|	*Empty*
Proxy|Web proxy (can be System, None or a URL)|System
Timeout|Timeout in seconds|10
XmlValueTypeAttribute|see description below|*Empty*

### DefaultXmlNameSpaceKey
The DefaultXmlNameSpaceKey is used in case an XML file has an implicit name space, which usually happens with Atom files. The example XML response below [from OData Atom] shows two explicit namespaces with prefixes d (`xmlns:d=`) and m (`xmlns:m=`), and an implicit namespace (`xmlns=`).

```xml
<?xml version="1.0" encoding="utf-8" standalone="yes" ?> 
<entry xml:base="http://services.odata.org/OData/OData.svc/" 
       xmlns:d="http://schemas.microsoft.com/ado/2007/08/dataservices" 
       xmlns:m="http://schemas.microsoft.com/ado/2007/08/dataservices/metadata" 
       xmlns="http://www.w3.org/2005/Atom">
  <id>http://services.odata.org/OData/OData.svc/Categories(0)</id> 
  <title type="text">Food</title> 
  <updated>2010-03-10T10:43:51Z</updated> 
  <author>
    <name /> 
  </author>
  <link rel="edit" title="Category" href="Categories(0)" /> 
  <link 
      rel="http://schemas.microsoft.com/ado/2007/08/dataservices/related/Products"
      type="application/atom+xml;type=feed" title="Products" 
      href="Categories(0)/Products" /> 
  <category term="ODataDemo.Category" 
      scheme="http://schemas.microsoft.com/ado/2007/08/dataservices/scheme" /> 
  <content type="application/xml"> 
    <m:properties> 
      <d:ID m:type="Edm.Int32">0</d:ID>
      <d:Name>Food</d:Name> 
    </m:properties> 
  </content>
</entry>
```

The issue with implicit name spaces is that XPath queries look for entities without name spaces by default, and because of this implicit namespace, none of the entities are found if you search for them without a namespace prefix. So the following won’t work:

```
| $id= | value from response matching | XPath: /entry/id |
```

Instead, we need a name space prefix to refer to. So if we use the default value atom, the query that does work will become:

```
| $id= |value from response matching | XPath: / atom:entry/atom:id |
```

If you don’t like the default value or if there is a conflict with another namespace, you can use `DefaultXmlNameSpaceName` to set the default namespace to another value. 

### XmlValueTypeAttribute
By default, any XML element is a string, so if you ask for the type via any of the fixtures, it will always give back System.String as the type. However, if you e.g. look at the OData example in the previous section, you will see in the last part of above XML document that this format specifies the data type in an attribute called `m:type`. This shows that the field `d.ID` has a type of `Edm.Int32`. By specifying the attribute that the fixture needs to look at in the `XmlValueTypeAttribute`, you can make it return this value. If that attribute is not there, then it will simply return its native type `System.String`. The default value is empty, which means it won’t use any attributes to try and determine the data type. 

### ContentTypeMapping
The fixture uses the returned content type to figure out whether the content is XML, JSON or Text. You can configure which content types map to XML and which map to JSON. You can also set a default. The standard setting maps `application/xml` to XML, `application/json` to JSON and `plain/text` to Text. Other content types will be mapped to JSON. As per the standard value in the table, each entry is expected on a line of its own; the content types are separated from their mappings with a colon (:) just like with the headers.

## Rest Tester

Rest Tester is a Script fixture.  It can be instantiated with a parameter (the endpoint URL) or without, in which case the endpoint needs to be set via the Endpoint property. 
The fixture has the following functions:
### Fixture Properties
Properties are functions that you can use for both set and get operations. If it helps for readability you can prepend the fixture with Set or Get to make the operation explicit, but it is not mandatory. If the property operation has a parameter then it is assumed to be a set, and otherwise it is a get. Set operations do not return a value, and get operations obviously return the value of the property.

End Point|Sets or gets the end point for the service (base URL)
--|--
Example(s): |\| End Point \| http:/mymachine.mydomain.com \|<br/>\| $endPoint= \| End Point \|

Request Body|Sets or gets the payload for the REST request
--|--
Example(s):	|\| Set Request Body \| {"value":"test data"} \|<br/>\| $body= \| Request Body \|<br/>\| show \| Get Request Body \|


