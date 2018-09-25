# Packet generator
The packet generator is a simple C++ code generator that reads from either the command line or one or multiple files. It implements a simple [IDL](https://en.wikipedia.org/wiki/Interface_description_language) described here. Both the command line and the file share the exact same schema. Following is the schema description.

A packet file is a simple text file that describes one field per line. The order of the lines matters as that's the order of the fields in the packet. The first line is always the `ePacketType` name of the packet. Empty lines are ignored and lines starting with `#` are considered as comments (ignored for now). Each line other than the first has the same format described below.

## Line format
Each line can either be an include or a member declaration. The order of includes/member declarations doesn't matter. It is possible to add all of the includes at the end of the packet, at the beginning or each include line could be located in between member declaration lines. Both formats are defined below.

### Include format
An include line has the following format: `include <filename>` the `include` keyword is necessary and the filename as well. The resulting C++ code will look like this: `#include <filename>`.
Example:
```
PAKCS_TEST
include string
include dataconsts.h
```

### Member declaration format
The member declaration format is more complex than the include line format. it is represented as follow:
`<type> <name> (args)*`
with `args` a space separated list of modifiers that change the generated code. That list can be empty.
A simple example would be:
```
PAKCS_TEST
uint8_t id
uint32_t data
```
You can use namespaces and templated types inside the generator, like this:
```
PAKCS_TEST
include string
std::string name
include vector
std::vector<uint32_t> data # This won't work right now, the missing modifier will be explained later in the document
```
The list of supported POD types is the following:
* int8_t
* uint8_t
* int16_t
* uint16_t
* int32_t
* uint32_t
* int64_t
* uint64_t
* float
* double
Fixed size arrays are also supported. Example: `uint8_t[MAX_EAUIPPED_ITEMS] items`. They implement indexed setters/getters, copy on assignment and are returned as raw pointers.
---
The list of possible modifiers is as follow:
* `&`: pass by const reference
* `=`: has a default parameter
* `[<size>]`: has a specific size
* `s(<type>)`: the size of the dynamic array should be sent with the given type
* `I`: the type implements the `ISerialize` interface
* `{<slot>}`: only the element at that index should be taken
* `(entityName::)?component::memberName(.method())?`: extract data from the component

We will now describe more in detail each modifier.

### `&` Modifier
The `&` modifier allows for passing members by const reference in the constructor and the setters/getters. An example would be:
```
PAKCS_TEST
include string
std::string name &
```
The name here will be passed by const reference.

### `=` Modifier
The `=` modifier is to specify a default parameter. Useful if you don't want to pass an argument in the constructor but still wish to have setters and getters for it. By default, all members are added to the constructor as required arguments.
The `=` modifier takes one argument: the default value. The default value has to be either a constant or a `constexpr` expression. You can also specify no default argument in which case the default constructor will be called for that type (this does not apply to POD types - all of the (u)int*_ts, which won't get initialized at all).
You can either specify the default argument just after the `=` sign or separated by a space. The default constructor is represented as `=`. Example:
```
PAKCS_TEST
uint8_t data =42 # will have the default value 42
float position_x = 3.f # will have the default value 3.0f
float position_y == # will stay uninitialized until you manually set it with a setter (`set_position_y(float)`)
include string
std::string name == # the default constructor for std::string will be called
```

### `[<size>]` Modifier
The `[<size>]` modifier allows you to specify a maximum size of the written data. Only used for std::string at the moment. Example: `std::string password [32]` will read and write exactly 32 characters, and doesn't look at `\0`s. Not additional `\0` is written after the string as the size is known (compared with normal std::string where the size isn't known and the reader relies on finding a `\0` to terminate the string).

### `s(<type>)` Modifier
The `s(<type>)` modifier allows you to specify the size type that will be written before a dynamic array. It is required with std::vector<>. The type should be one of the supported POD types. Example: `std::vector<uint32_t> items s(uint8_t)`.

### `I` Modifier
The `I` modifier indicates to the generator that the type should be serialized and deserialized using the `ISerialize` interface. The type is expected to implement the interface. This is mostly used with a collection of objects like std::vector<>. Example: `std::vector<RoseCommon::Item> items I`

### `{<slot>}` Modifier
The `{<slot>}` modifier indicates to the generator that we only want one element of an array while calling the constructor. This is only used with the ECS extracted data. the generated code tests if the slot is inside the boundaries of the array. The slot can be either a constant or a variable. Example: `uint16_t item Inventory::items {0}` will only get the item at position 0 of the inventory.

### ECS Modifier
Because we are using internally an ECS, it is important for the packet generator to support the automated extraction of data from an entity. This  modifier allows you to describe where the packet should find the data inside the entity.

`(entityName::)?component::memberName(.method())?`
The entityName can be omitted and will be `entity` by default. If you want to give a different name or support multiple entities, you can change that name. The generated code will take it into account.
The component is the component name. It supports nested namespaces if you put it into quotes. So `"RoseCommon::Item"` is a valid component name, but `RoseCommon::Item` is not.
The member name will automatically add `_` to its name if you don't add it.
You can additionally add a method name to call on the component member. This method will be called after a `{<slot>}` if one is precised.

## Examples
You can find all current packets and their implementation in src/rosecommon. Additionally here are some complex examples explained:
```
PAKCS_TEST
uint8_t slot
uint16_t item Inventory::items.getVisible() {slot}
float x Position::x
float y Position::y
```
This packet will take a slot and an entity in `makePacket<>()` and build a packet with the item in the provided slot.

```
PAKCS_TEST
std::vector<ChannelListReply::ChannelInfo> channels I s(uint8_t) &
```
This will store the items in an array using ISerialize.

```
PAKCS_TEST
uint16_t id_attacker EntityA::BasicInfo::id
uint16_t id_defender EntityB::BasicInfo::id
uint16_t damage EntityA::"RoseCommon::Damage"::value
uint8_t slot
uint16_t item EntityA::Inventory::items.getVisible() {slot}
```
This packet will encode the id of two different entities, a damage value from entityA, a slot and an item from that slot.