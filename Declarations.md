CoreDSL 2 supports C-like declarations and initializations, and recognizes the `extern`, `volatile` and `register` keywords.
Additionaly, [attributes](https://github.com/Minres/CoreDSL/wiki/Attributes) may be present to augment an object.
Note that only specific forms of declarations are allowed in the [architectural_state](https://github.com/Minres/CoreDSL/wiki/Structure-and-concepts#architectural-state) sections.
Registers, address spaces, aliases, and user-defined data types cannot be declared in an instruction's [behavior](https://github.com/Minres/CoreDSL/wiki/Structure-and-concepts#behavior) specification.
