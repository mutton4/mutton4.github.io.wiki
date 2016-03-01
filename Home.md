## Introduction

The OJAI API library provides a standard for creating, reading, updating, and deleting unstructured, semi-structured, and structured data that resides in documents. OJAI documents are based on the JSON data model, supporting all data types that are natively supported by JSON and supporting a number of other data types in addition. 

For this 1.0 release, uses of OJAI are restricted to the reference implementation that is included in the OJAI library and to MapR's implementation of OJAI for MapR-DB. The reason for this restriction is that OJAI does not yet provide means of creating connections to document stores.


Starting with the 2.0 release, you will be able to write implementations to work with OJAI documents in any document store, such as MapR's MapR-DB, MongoDB, Apache Drill, and relational databases.

The OJAI API library is organized into two primary categories: interfaces for working with documents, and interfaces for working with document stores. The first category is subdivided into interfaces that use a DOM-based model that is appropriate for working with small to medium-sized documents, and interfaces that use an event-driven model that allows for high-performance actions on large documents.

The reference implementation that is included in the OJAI library implements the first category of interfaces: those for working with documents. The implementation lets you create, read, modify, and view JSON documents in memory. These features are illustrated with a number of code samples.

After reading this guide to the OJAI API library, you can refer to the [Javadoc](http://ojai.github.io/javadocs/latest/) for more details.

## Documents

The OJAI API library is centered around documents that follow a JSON-like data model. Documents can describe entities such as products, people, and places, much more easily and in greater detail than can tables in relational databases. The greater flexibility and richness are due to the lack of schemas in documents, the ability to nest data within other data, the ability to create arrays, and in general the ability to range from simple to very complex data within a single document.

An OJAI document is a tree of fields. Each field has a type and a value, and also has either a name or an array index. Field names are strings. The root of each document is a map.

For example, an online retailer of sports equipment might have this OJAI document for storing data about a set of bicycle pedals:

    {
      "_id" : "2DT3201",
      "product_ID" : "2DT3201",
	  "name" : " Allegro SPD-SL 6800",
	  "brand" : "Careen",
	  "category" : "Pedals",
	  "type" : "Components,
	  "price" : 112.99,

	  "features" : [
		"Low-profile design",
		"Floating SH11 cleats included"
	  ],

	  "specifications" : {
		"weight_per_pair" : "260g",
		"color" : "black"
	  }
    }
    
Field names can include any UTF-8 characters. `_id` is a special field name used in some document stores, such as MapR-DB and MongoDB, for a field that holds the unique identifier for a document. Field names that begin with the dollar-sign character ($) are discouraged because some document stores, such as MongoDB, use this character to designate keywords.

### Data Types

OJAI documents can contain scalar data, nested documents (maps), and arrays.

####Scalar Data

These fields can contain strings or numbers. The scalar fields in the sample document are highlighted in bold below.

<pre>
{
   <b>"_id" : "2DT3201",
   "product_ID" : "2DT3201",
   "name" : " Allegro SPD-SL 6800",
   "brand" : "Careen",
   "category" : "Pedals",
   "type" : "Components,
   "price" : 112.99,</b>
	  
   "features" : [
     <b>"Low-profile design",</b>
     <b>"Floating SH11 cleats included"</b>
   ],
	  
   "specifications" : {
     <b>"weight_per_pair" : "260g",
     "color" : "black"</b>
 }
}
</pre>
Scalar fields can contain the following data types:

| Data Type | Description |
|-----------|-------------|
| Binary    | An uninterpreted sequence of bytes.|
| Boolean   | A data type of two possible values that are typically denoted by true and false.|
| Byte      | A 8-bit signed integer.|
| Date      | A 32-bit integer representing the number of DAYS since epoch, i.e. January 1, 1970 00:00:00 UTC. The value is absolute and is time-zone independent.|
| Double    | A double-precision 64-bit floating-point number.|
| Float     | A single-precision 32-bit floating-point number.|
| Int       | A 32-bit signed integer.|
| Long      | A 64-bit signed integer.|
| Short     | A 16-bit signed integer.|
| String    | A sequence of characters.|
| Time      | A 32-bit integer representing time of the day in milliseconds. The value is absolute and is time-zone independent.|
| Timestamp | A 64-bit integer representing the number of milliseconds since epoch, i.e. January 1, 1970 00:00:00 UTC. Negative values represent dates before epoch.|



### Nested Documents (Maps)

These fields can contain documents that themselves contain scalar data, nested documents, and arrays. The nested document in the sample document is highlighted in bold below.


<pre>
{ 
  "_id" : "2DT3201",
  "product_ID" : "2DT3201", 
  "name" : " Allegro SPD-SL 6800",
  "brand" : "Careen",
  "category" : "Pedals",
  "type" : "Components,
  "price" : 112.99,

  "features" : [
	"Low-profile design",
	"Floating SH11 cleats included"
  ],

  <b>"specifications" : {
	"weight_per_pair" : "260g",
	"color" : "black"
  }</b>
}
</pre>

It is up to OJAI implementations to determine the order in which fields are stored within maps.


### Arrays

These fields contain lists of values that are accessible by means of index numbers. The values can be scalar, documents, arrays, or a combination of any of these types. For example, the array in the sample document is highlighted in bold below and contains scalar values.

<pre>
{ 
  "_id" : "2DT3201",
  "product_ID" : "2DT3201", 
  "name" : " Allegro SPD-SL 6800",
  "brand" : "Careen",
  "category" : "Pedals",
  "type" : "Components,
  "price" : 112.99,

  <b>"features" : [
	"Low-profile design",
	"Floating SH11 cleats included"
  ],</b>

  "specifications" : {
	"weight_per_pair" : "260g",
	"color" : "black"
  }
}
</pre>

## Schema Flexibility

The structure of each document, called the document's schema, is easy to change. Simply add new fields. For example, if the online retailer wanted to allow customers to review products, it would be simple to add the reviews to any document for a product.

In this example, highlighted in bold, the comments are added as in an array of documents:

<pre>
{ 
  "_id" : "2DT3201",
  "product_ID" : "2DT3201", 
  "name" : " Allegro SPD-SL 6800",
  "brand" : "Careen",
  "category" : "Pedals",
  "type" : "Components,
  "price" : 112.99,

  "features" : [
	"Low-profile design",
	"Floating SH11 cleats included"
  ],

  "specifications" : {
	"weight_per_pair" : "260g",
	"color" : "black"
  }
  
  <b>"comments" : [
    {
      "username" : "hlmencken",
      "comment" : "Best money I ever spent!"
    },
    {
      "username" : "vwoolf",
      "comment" : "What hlmencken said!"
    }    
  ]</b>
}
</pre>

# Interfaces for Working with Documents

The OJAI library provides two types of APIs for creating, reading, and updating documents within the context of a client application: Document Object Model (DOM)-based APIs and event-driven APIs. 

## Document Object Model-based APIs

When a client application calls one of these APIs in the context of a particular `Document` object, a model of the document represented by the `Document` object is created in memory on the client. 

For example, suppose you had a document with this schema:

<pre>
{
  "a" : int,
  "b" : {
    "d" {
      "g" : "string",
      "h" : short,
      "i" : [long, long, long]
    },
    "e" : "string"
  },
  "c" : {
    "f" : "string"
  }
}
</pre>

The document, which itself is a map, contains a map at field `b`, a map at field `d`, and another map at field `c`. The document also contains an array at field `i`. 

An application calls a `set()` method to change the value of one of the elements in the array at `i`. The OJAI implementation that the application is running against must represent the existing document in memory as a tree. The implementation can then locate the element and change its value.

Represented as a tree, the document would look like this, where the pairs of curly braces indicate that the node contains a map and the pair of straight braces indicate that the node contains an array:

![DOM tree](https://github.com/mutton4/mutton4.github.io/blob/master/dom_3.png)

When you use APIs that are based on document object models, applications insert fields and set values by using `set()` methods, and retrieve values by using `get()` methods. Applications specify fields in these methods by providing field paths. A field path is the name of each field in sequence that leads to the particular field that a `set()` or `get()` method to act on. The field names are separated by periods in a syntax called dotted notation.

For example, the following table lists the fields of this document and their field paths:

Field | Field Path 
------------ | ------------- 
a | a  | 
b | b  | 
c | c |
d | b.d |
e | b.e |
f | c.f |
g | b.d.g |
h | b.d.h |
i | b.d.i<br>Values in i:<br> b.d.i[0]<br> b.d.i[1]<br>b.d.i[2]|

Suppose the document were in a `Document` object named `exampleDoc`. To set the value of `g`, an application could call a `set()` method like this:

    exampleDoc.set("b.d.g", "new value");

There are two `set()` methods defined for every supported data type: one takes the field path as a `String` and the other takes the field path as a `FieldPath` object.

To retrieve the value of `g`, the application could call this `get()` method:

    exampleDoc.getString("b.d.g");

As with the `set()` methods, there are two `get()` methods defined for every supported data type: one takes the field path as a `String` and the other takes the field path as a `FieldPath` object. 

These DOM-based APIs are defined in the `Document` interface. Because they require document object models to be built in memory, they are useful for small or medium-sized documents.

## Event-driven APIs

Whereas the DOM-based APIs require a document to be represented as a tree in client memory, these APIs bypass that requirement by treating each document as a series of events. To illustrate this concept, let's look at the each of the two interfaces where these APIs are defined: `DocumentBuilder` and `DocumentReader`

### `DocumentBuilder`

Rather than using `set()` methods to build a `Document` object and passing a field path into each `set()` method, applications that use a `DocumentBuilder` object create the fields in a `Document` object sequentially.

For example, let's look again at the sample document that we used to describe the DOM-based APIs:

<pre>
{
  "a" : int,
  "b" : {
    "d" {
      "g" : "string",
      "h" : short,
      "i" : [long, long, long]
    },
    "e" : "string"
  },
  "c" : {
    "f" : "string"
  }
}
</pre>

With a `DocumentBuilder`, an application would create this document in a `Document` object by following these steps:

1. Add a new map. The whole of any document is contained in a map.
2. Put the new field `a` and give it an integer value.
3. Put the new field `b` and make it a map.
4. Put the new field `d` and make it a map.
5. Put the new field `g` and give it a string value.
6. Put the new field `h` and give it a short value.
7. Put the new field `i` and make it an array.
8. Add three long values to the array.
9. End the array.
10. End the map that starts at field `d`.
11. Put the new field `e` and give it a string value.
12. End the map that starts at field `b`.
13. Put the new field `c` and make it a map.
14. Put the new field `f` and give it a string value.
15. End the map that starts at field `c`.
16. End the map that contains the document.

Because each method is called within the context of the current position in the document, OJAI implementations do not need to represent documents in memory as trees and applications do not need to provide field paths. 

### `DocumentReader`

Rather than using get() methods to read from a `Document` object and passing a field path into each `get()` method, applications can move through documents with `DocumentReader` objects. As with `DocumentBuilder` objects, context of the current position in a document matters for `DocumentReader` objects. To a `DocumentReader`, each field:value pair, each start and end to a map, and each start and end to an array is an event. As an application uses a `DocumentReader` to read a document, the application moves from event to event by calling the `next()` method.

These are the different types of events that a `DocumentReader` can encounter:

Event Type | Constant 
------------ | ------------- 
Reading a node that has a scalar value | BINARY <br>BOOLEAN <br>BYTE <br>DATE <br>DECIMAL <br>DOUBLE <br>FLOAT <br>INT <br>INTERVAL <br>LONG <br>NULL <br>SHORT <br>STRING <br>TIME <br>TIMESTAMP   | 
Reading the start or end of an array | START_ARRAY<br>END_ARRAY  | 
Reading the start or end of a map | START_MAP<br>END_MAP |

For example, the following diagram is based on the same document that is used in the example for DOM-based APIs. On the left is a representation of the document as a document object model, while on the right is a representation of the document as a sequence of events. Remember that the representation on the right is only an illustration of the concept of event-driven APIs. OJAI implementations do not need to construct such representations in memory. Only one event at a time is held in memory. 

![Comparison](https://github.com/mutton4/mutton4.github.io/blob/master/events_7.png)

Suppose that an application attempts to read the first value that is in the array at `i`. If the application were to use a `get()` method (a DOM-based API) in a `Document` object, the OJAI implementation would create the document object model in memory. The application would pass the field path `b.d.i[0]` in the `get()` method. The implementation would then traverse the tree to the first element in the array and then return the value.

If the application were to use a `DocumentReader`, it would follow these steps:

1. Call `next()` to enter the document. The implementation would return the event at the first node in the document. That event is START_MAP.
2. Call `next()` to move to the next node. The implementation would return the field name and the event.
3. Repeat step 2 until arriving at the node that represents the first element in the array. Because the application would be tracking its location in the document on the basis of the events is has encountered and the names of the fields, the application would stop moving through the document after the implementation returns the value of the array element.

In this second scenario, the document is not constructed in memory ahead of time. Therefore, the events that appear in the diagram after the first array element never take place. The diagram represents all of the events that would arise if an application were to use a `DocumentReader` to read the entire document.

## `DocumentStream`

Document streams can contain one or more documents. There are three main ways that client applications can use them:

* Client applications can add documents to them as Document objects or by using `DocumentBuilder` objects, and then pass the loaded `DocumentStream` objects to document stores, where the documents can be inserted, replace existing documents, or be deleted. 
* Client applications receive results of queries in `DocumentStream` objects from document stores. To access the results, applications can call either the `DocumentStream.iterator()` method to get an `Iterator` of `Document` objects or the `DocumentStream.documentReaders()` method to get an `Iterable` of `DocumentReader` objects.
* Client applications can stream documents into them from input streams, using document listeners to receive documents that become available.

# Interfaces for Working with Document Stores

These interfaces define APIs that are run against document stores.

## `DocumentStore`

This interface defines APIs for inserting, replacing, querying, and deleting documents that are in document stores. It also defines some APIs for incrementing values in documents and one API for performing mutations on documents.

## `QueryCondition`

Several of the `find()` methods in `DocumentStore`, used for querying documents, take `QueryCondition` objects. The `QueryCondition` interface defines APIs that you can use to create search criteria for queries. `QueryCondition` objects are built from one condition, two or more conditions grouped into an AND block, two or more conditions grouped into an OR block, or a combination of these three elements.

A number of the APIs take a constant that defines the comparison between the value of a specified field and another value. These constants are defined by the enum `QueryCondition.Op`.

For example, a set of conditions could look similar to this one:

<pre>
is(<i>fieldpath</i>, EQUAL, <i>value</i>)
and()
     is(<i>fieldpath</i>, LESS_OR_EQUAL, <i>value</i>)
     like(<i>fieldpath</i>, <i>string</i>)
close()
</pre>

## `DocumentMutation`

This interface defines APIs for building mutations to perform on documents that are already in document stores. For example, it defines APIs to set values, set or replace values, append values, merge values, and increment values. These objects can then be passed to `DocumentStore.checkAndMutate()` and `DocumentStore.update()` to carry out the changes to specified documents.

# Compiling Applications

Before compiling applications that implement the OJAI API library:

* Ensure that you have installed Oracle JDK 1.7 or the OpenJDK equivalent on the systems where your client applications will run, and that you have set the environment variable `JDK_HOME` and the `PATH` environment variable to `JDK_HOME/bin`.
* Ensure that you have installed Maven and set the Maven home environment variable.

To compile applications from the command line, run `mvn clean install -Prelease`. 

To compile applications from an IDE, import the pom.xml file from the repository into the IDE or add the following dependency to your project's `pom.xml` file.

    
     <dependency>
         <groupId>org.ojai</groupId>
         <artifactId>ojai</artifactId>
         <version>1.0</version>
     </dependency>
    
# Getting Started with the Reference Implementation

The OJAI API library includes an implementation that lets applications create, read, and update JSON documents on client systems. This reference implementation does not implement any of the interfaces that work with document stores. 

You can write applications that create documents from files, strings, Java objects that use JavaBean semantics, `DocumentBuilder` objects, or `DocumentStream` objects. 

## Supported Data Types

The sample implementation of OJAI supports the following basic JSON types:

* Array - An ordered list of zero or more values, which be of any type
* Boolean - True or false
* null - An empty value
* Number - A signed integer or floating point number (double or float) supported in OJAI using a long integer
* Object - An unordered collection of key-value pairs, supported in OJAI using a map having unique key strings
* String - A string of zero or more characters

To use the data types that are not supported by JSON, you include values in maps that have the following syntax:

    
    "field_name" : { "$data_type_tag" : value }
    
Here is the list of data types that are supported with this method:

Field | Field Path 
------------ | ------------- 
BINARY | `$binary`  | 
BYTE, INT, LONG, SHORT | `$numberLong`  | 
DATE | `$dateDay` |
DECIMAL | `$decimal` |
INTERVAL | `$interval` |
TIME | `$time` |
TIMESTAMP | `$timestamp` |

You can access the data that uses these data types exactly as you would access the data that uses the basic JSON data types.

## Using the Document Object Model-Based APIs to Create and Read JSON Documents

As described in Document Object Model-based APIs, the Document interface defines `set()` and `get()` methods that applications can use to create and read documents. Each call to one of these methods requires the calling application to represent the current document as a tree in memory, so that the OJAI implementation can follow the field paths that are passed in the methods.

### Creating JSON Documents

This method of creating Document objects makes use of the Json factory class, which is unique to this reference implementation. For example, suppose that an application was required to create a document that had this structure:

<pre>
{
  "a" : int,
  "b" : {
    "d" {
      "g" : "string",
      "h" : short,
      "i" : [long, long, long]
    },
    "e" : "string"
  },
  "c" : {
    "f" : "string"
  }
}
</pre>

By using `set()` methods that are defined in the `Document` interface, the application might build the `Document` object like this:

    
<pre>
Document exampleDoc = Json.newDocument();
exampleDoc.set("a", int);

Map<String, Object> innerMap = new LinkedHashMap<String, Object>();
Map<String, Object> outerMap = new LinkedHashMap<String, Object>();
innerMap.put("g", "string");
outerMap.put("d", innerMap);
exampleDoc.set("b", outerMap);

exampleDoc.set("b.d.h", short);

long[] longArray = { long, long, long };
exampleDoc.setArray("b.d.i", longArray);

exampleDoc.set("b.e", "string");

Map<String, Object> smallMap = new LinkedHashMap<String, Object>();
smallMap.put("f", "string");
exampleDoc.set("c", smallMap);
</pre>

### Reading JSON Documents

The `Document` interface defines a number of `get()` methods for reading the values of fields. The following examples use this document:

<pre>
{
  "a" : int,
  "b" : {
    "d" {
      "g" : "string",
      "h" : short,
      "i" : [long, long, long]
    },
    "e" : "string"
  },
  "c" : {
    "f" : "string"
  }
}
</pre>

#### Reading the Value of a Scalar Field

To read the value of field `h`, an application would use one of the `getShort()` methods. In this example, the `getShort(String fieldPath)` method is used, where fieldpath is the path to field `h` in dotted notation:

    
    System.out.println(exampleDocument.getShort("b.d.h"));
    
To read the value of field `g`, an application would use one of the `getString()` methods:

    System.out.println(exampleDocument.getString("b.d.h"));

#### Reading a Map

To read the map `d`, an application would use one of the `getMap()` methods, as in this example:

    System.out.println(exampleDocument.getMap("b.d"));

#### Reading an Element in an Array

To read the third element in the array `i`, an application would use one of the `getLong()` methods. The field path would include the index of the array element, as in this example:

    System.out.println(exampleDocument.getLong("b.d.i[2]"));

## Using the Event-Based APIs to Create and Read JSON Documents

As described in Event-driven APIs, the APIs that are defined in the `DocumentBuilder` and `DocumentReader` interfaces treat documents as a sequence of events. 

### Creating JSON Documents

This example creates a `DocumentBuilder` object by using the `Json` factory class.

This is the JSON document that is built:

<pre>
{
  "a" : int,
  "b" : {
    "d" {
      "g" : "string",
      "h" : short,
      "i" : [long, long, long]
    },
    "e" : "string"
  },
  "c" : {
    "f" : "string"
  }
}
</pre>

Here is the sample code for the `DocumentBuilder`:

<pre>
DocumentBuilder example = Json.newDocumentBuilder();
example.addNewMap();
example.put("a", int);
example.putNewMap("b");
example.putNewMap("d");
example.put("g", "string");
example.put("h", short);
example.putNewArray("i");
example.add(long);
example.add(long);
example.add(long);
example.endArray();
example.endMap();
example.put("e", "string");
example.endMap();
example.putNewMap("c");
example.put("f", "string");
example.endMap();
example.endMap();
</pre>

### Reading JSON Documents

As described in `DocumentReader`, document readers move sequentially through documents. Each node is interpreted as an event of one of these types:

* A scalar data type
* The start or end of a map
* The start or end of an array

In the reference JSON implementation, applications can use document readers to get values from JSON documents. For example, suppose an application reads a document that has this structure:

<pre>
{
  "a" : int,
  "b" : {
    "d" {
      "g" : "string",
      "h" : short,
      "i" : [long, long, long]
    },
    "e" : "string"
  },
  "c" : {
    "f" : "string"
  }
}
</pre>

The following example method parses the document that is contained in a `DocumentReader` object. If the method finds an event that is a STRING and for which the corresponding field name is `e`, then the method prints the value of the field to standard output.

<pre>
private void listStringValuesForE(DocumentReader reader) {
        EventType et = null;
        String fieldName = null;
        while ((et = reader.next()) != null) {
            if (et == EventType.STRING) {
                fieldName = reader.getFieldName();
                if (fieldName.equals("e")) {
                    System.out.println("Value of field e: " + reader.getString());
                }
            }
        }
    }
</pre>

## Using `DocumentStream` Objects to Create JSON Documents from JSON Files

Suppose that you have a file named examples.json that contains three documents:

<pre>
{
  "a" : 1,
  "b" : 2,
  "c" : 3,
  "d" : [4, 5, 6]
}

{
  "a" : { "b" : 2},
  "c" : 3,
  "d" : 4,
  "e" : [5, 6, 7]
}

{
  "a" : 1,
  "b" : { "c" : [2, 3, 4], "d" : [4, 5, 6] }
}
</pre>

Applications can read the file and copy the documents into a `DocumentStream` object, as in this example: 

<pre>
try (InputStream in = new FileInputStream("examples.json");
     DocumentStream stream = Json.newDocumentStream(in)) 
</pre>

To process the documents that are in a `DocumentStream`, use its `iterator()` method to return an `Iterator` of `Document` objects or its `documentReaders()` method to return an `Iterable` of `DocumentReader` objects.

This example calls the `iterator()` method:

<pre>
try (InputStream in = getJsonStream("examples.json");
         DocumentStream stream = Json.newDocumentStream(in)) {

      Iterator<Document> it = stream.iterator();
      Document document;
      while (it.hasNext()) {
        System.out.println(document.asJsonString());
        document = it.next();
      }
    }
</pre>

This example calls the `documentReaders()` method:

<pre>
try (InputStream in = getJsonStream("examples.json");
         DocumentStream stream = Json.newDocumentStream(in)) {

      Iterable<DocumentReader> it = stream.documentReaders();
      for (Document document : it) {
        System.out.println(document.asJsonString());
      }
    }
</pre>

In both cases, the output is the same:

    {"a":1,"b":2,"c":3,"d":[4, 5, 6]}
    {"a":{"b":2},"c":3,"d":4,"e":[5, 6, 7]}
    {"a":1,"b":{"c":[2, 3, 4],"d":[4, 5, 6]}}
    
Only one call is allowed to the `iterator()` or `documentReaders()` method for a particular `DocumentStream`. Also, if one of these methods is called, the other cannot subsequently be called.

If an application calls `iterator()`, the `DocumentStream` returns an `Iterator` of `Document` objects. To read values from these objects, the application uses the DOM-based get() APIs. 

If the application calls `documentReaders()`, the `DocumentStream` returns an `Iterable` of `DocumentReader` objects. To read values from the documents, the application uses the event-driven APIs that are defined in `DocumentReader`. 

You can populate a document stream with documents from any input stream. By implementing a `DocumentListener` on such document streams, applications can receive Document objects as they become available. This example demonstrates this feature, creating a document stream with the method `Json.newDocumentStream(InputStream in)` from the reference implementation:

<pre>
DocumentStream stream = Json.newDocumentStream(in);

stream.streamTo(new DocumentListener() {

  @Override
  public boolean documentArrived(Document document) {
    System.out.println("Document arrived: " + document.asJsonString());
    if ("last_id_to_process".equals(document.getIdString())) {
      return false;
    } else {
      return true;
    }
  }

  @Override
  public void failed(Exception e) {
    System.out.println("Error occurred: " + e.getMessage());
  }

  @Override
  public void eos() {
    System.out.println("Reached end of document stream.");
  }
});
</pre>

## Creating JSON Documents from Objects that Use JavaBean Semantics and Vice-Versa

The `Json` factory class in the reference implementation contains the method `newDocument(Object bean)` for creating `Document` objects from Java objects that use JavaBean semantics. The `Document` interface contains the `toJavaBean(Class<T> beanClass)` method for converting JSON documents to these objects.

Java objects that are used to create JSON documents must have public member fields or public `set()` and `get()` methods for fields.

For example, suppose that an application uses this object:

<pre>
public class User {

    private String id;
    private String firstName;
    private String lastName;
    private Date dob;
    private List<String> interests;

    public User() {
    }

    public String getId() {
        return id;
    }

    public void setId(String id) {
        this.id = id;
    }

    public String getFirstName() {
        return firstName;
    }

    public void setFirstName(String firstName) {
        this.firstName = firstName;
    }

    public String getLastName() {
        return lastName;
    }

    public void setLastName(String lastName) {
        this.lastName = lastName;
    }

    public Date getDob() {
        return dob;
    }

    public void setDob(Date dob) {
        this.dob = dob;
    }

    public List<String> getInterests() {
        return interests;
    }

    public void setInterests(List<String> interests) {
        this.interests = interests;
    }

    public void addInterest(String interest) {
        if (interests == null) {
            interests = new ArrayList<String>();
        }
        interests.add(interest);
    }

@Override
public String toString() {
    return "User{" +
    "interests=" + interests +
    ", id='" + id + '\'' +
    ", firstName='" + firstName + '\'' +
    ", lastName='" + lastName + '\'' +
    ", dob=" + dob +
    '}';
    }
}
</pre>

The application creates an instance of the bean:

<pre>
User user = new User();
user.setId("mcjou");
user.setFirstName("Marie-Claude");
user.setLastName("Jousset");
user.setDob(Date.valueOf("1980-10-13"));
user.addInterest("html");
user.addInterest("css");
user.addInterest("js");
</pre>

Then, the application creates a `Document` object from the bean:

    Document userDoc = Json.newDocument(user);
    
The reference implementation supports Jackson annotations in such Java objects that use JavaBean semantics. See jackson-annotations. 

The application can convert the object to a `Document` object like this:

    User user = userDoc.toJavaBean(User.class);

## Creating JSON Documents from Strings

The `Json.newDocument(String string)` method lets applications create new `Document` objects from strings. For example, suppose an application was required to create a `Document` object for this JSON document:

<pre>
{
  "a" : int,
  "b" : {
    "d" {
      "g" : "string",
      "h" : short,
      "i" : [long, long, long]
    },
    "e" : "string"
  },
  "c" : {
    "f" : "string"
  }
}
</pre>

The application could do so like this:

<pre>
Document exampleDocument = Json.newDocument(
  "{\n" +
  "\"a\" : value,\n" +
  "\"b\" : {" +
  "\"d\" : {" +
  "\"g\" : \"value\",\n" +
  "\"h\" : value,\n" +
  "\"i\" : [value, value, value]\n" +
  "},\n" +
  "\"e\" : \"value\"\n" +
  "},\n" +
  "\"c\" : {" +
  "\"f\" : \"value\"\n" +
  "}\n" +
  "}");
</pre>

## Viewing JSON Documents

A simple way to view the JSON document that is in a `Document` object is to convert the object to a string. For instance, suppose that the `Document` `exampleDocument` contained this content:

<pre>
{
  "a" : int,
  "b" : {
    "d" {
      "g" : "string",
      "h" : short,
      "i" : [long, long, long]
    },
    "e" : "string"
  },
  "c" : {
    "f" : "string"
  }
}
</pre>

An application could display the content in standard output like this:

    System.out.println(exampleDocument.asJsonString());

The output is unformatted:

    {"a":value,"b":{"d"{"g":"value","h":value,"i":[value,value,value]},"e":"value"},"c":{"f":"value"}}

To format the output, the application could use the version of the `asJsonString()` method that takes an instance of `JsonOptions`. The application could then call the `JsonOptions.pretty()` method:

    System.out.println(exampleDocument.asJsonString( new JsonOptions().pretty()));

The output appears in multiple indented lines as it does at the top of this section.

If a document includes tags for using data types that are not supported natively by JSON, you can display the tags in the output by calling the `JsonOptions.withTags()` method.

### Example

This JSON document demonstrates the use of both the data types that are supported in JSON and the extended data types:

<pre>
{
    "data_types_supported_in_JSON" : {
        "sample_array" : [42, "open sesame", 3.14, {"$dateDay": "2016-02-22"}],
        "sample_boolean" : true,
        "sample_double" : 1.7976931348623157e308,
        "sample_float" : 3.4028235E38,
        "sample_null": null,
        "sample_string": "eureka"
    }

    "data_types_not_supported_in_JSON" : {
        "sample_binary" : {"$binary" : "base64_encoded_binary_value"},
        "sample_byte" : {"$numberLong": 127},
        "sample_date": {"$dateDay": "2016-02-22"},
        "sample_decimal": {"$decimal": "12345678901234567890189012345678901.23456789"},
        "sample_int": {"$numberLong": 2147483647},
        "sample_interval" : {"$interval" : "ISO 8601 precise format string"},
        "sample_long":{"$numberLong": 9223372036854775807},
        "sample_short": {"$numberLong": 32767},
        "sample_time" : {"$time" : "10:26:12.487"},
        "sample_timestamp" : {"$date" : "2016-02-22T10:26:12.487+Z"}
}
</pre>

By default, when you write a `Document` to a string, the tags are not included in the output. Suppose that you were to print this document to standard output, where the `JsonOptions` class lets you format output:

    System.out.println(Json.toJsonString(dataTypesDocument, new JsonOptions().pretty()));

The output would look like this:

<pre>
{
    "data_types_supported_in_JSON" : {
        "sample_array" : [42, "open sesame", 3.14, {"$dateDay": "2016-02-22"}],
        "sample_boolean" : true,
        "sample_double" : 1.7976931348623157e308,
        "sample_float" : 3.4028235E38,
        "sample_null": null,
        "sample_string": "eureka"
    }

    "data_types_not_supported_in_JSON" : {
        "sample_binary" : "base64_encoded_binary_value",
        "sample_byte" : 127,
        "sample_date": "2016-02-22",
        "sample_decimal": "12345678901234567890189012345678901.23456789",
        "sample_int": 2147483647,
        "sample_interval" : "ISO 8601 precise format string",
        "sample_long" : 9223372036854775807,
        "sample_short": 32767,
        "sample_time" : "10:26:12.487",
        "sample_timestamp" : "2016-02-22T10:26:12.487+Z"
}
</pre>

However, if you wanted to display the tags and did not care about the formatting, your application could use the `withTags()` method instead of the `pretty()` method:

    System.out.println(Json.toJsonString(dataTypesDocument, new JsonOptions().withTags()));

If you wanted both to format the output and display tags, your application could include these lines like these instead:

<pre>
JsonOptions opts = new JsonOptions();
opts.setPretty(true);
opts.setWithTags(true);

System.out.println(Json.toJsonString(dataTypesDocument, opts);
</pre>