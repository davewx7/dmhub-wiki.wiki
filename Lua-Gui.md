The Lua Gui system is DMHub's system for developing user interface elements. The entire user interface of DMHub is built using this system.

DMHub's Guis are made up of **User Interface Elements** often just called **Elements**. Elements are organized in a hierarchy, nesting inside each other. When you want to add a user interface component to DMHub, such as [[Dockable Panels]] you will have to write a function that returns a User Interface Element, usually this parent element will have many other Elements nested inside it.

*Note: Examples on this page will include only the code for creating user interface elements. For the surrounding code to register a user interface, see the [[Dockable Panels]] page to be able to use the examples for yourself.*


