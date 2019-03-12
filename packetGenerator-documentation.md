# Packet generator
The [packet generator](https://github.com/dev-osrose/IDL) is a C++ code generator that reads from one or multiple files. It implements a simple [IDL](https://en.wikipedia.org/wiki/Interface_description_language) described here.

The format of a packet file is XML. A packet file contains only one root element, the `<packet>` element. This in turn can contain elements, definitions or nothing. The root element has one required parameter: `ePacketType`.

The simplest packet file would then be:
```xml
<packet ePacketType = "PAKCS_TEST">
</packet>
```