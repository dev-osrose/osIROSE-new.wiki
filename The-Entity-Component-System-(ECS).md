# Entity system, generalities
The Entity Component System (ECS) is a design pattern that allows you to decouple your data and your logic. Most games are moving away from OO and are increasingly using ECS. This is because it allows for greater flexibility and less boilerplate code. It also has drawbacks, namely it is hard to be thread safe and it can be hard to express events between entities. We chose to use the ECS because it makes perfect sense for a server. We have a lot of data that is similar (the players, the objects, the npcs and so on). It brings some complexity, notably for interactions between entities (for example, parties or combat).

So how did we decompose the logic.

Entities are indexes in a table (imagine a vector), with a version. The version is here to be able to reuse the same index and detect if you're not referring to the correct entity. This allows you to delete and add entities at will.
We then have components. in our case, we decided to split the components to have maximum reusability. Thus a NPC will share the same components as a monster and a character (for example, the basic informations, the position). Each entity can have every component. So a character could have an AI or a monster could be (in theory) player controlled.
The systems are where all of the logic is contained. They take one or two entities and their components and execute logic on the data. The systems do not care if the entity is a NPC or a character, as long as the entity has the required components, it'll execute the logic on it. Our systems are decomposed in a few basic blocks: chat, map, movement, and so on.


# Our implementation
We chose to use a compile time entity system. Our components are simple structs declared in rosecommon (folder components). Our systems are simple classes declared in map (folder systems). We also have a system manager that holds onto the systems, update them and correctly dispatches incoming packets to the systems that registered for it. Multiple systems can listen for the same packet (for example, the map system and the movement system could listen to the move packet, one for updating the visibility grid and the other to actually move the character).

---
Links:
https://www.gamasutra.com/blogs/TobiasStein/20171122/310172/The_EntityComponentSystem__An_awesome_gamedesign_pattern_in_C_Part_1.php
https://en.wikipedia.org/wiki/Entity%E2%80%93component%E2%80%93system