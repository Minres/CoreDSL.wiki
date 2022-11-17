CoreDSL 2 supports C-like declarations and initializations.
Additionally, [attributes](https://github.com/Minres/CoreDSL/wiki/Attributes) may be present to augment an object.
Unitialized variables have an undefined value.

Inside [architectural_state](https://github.com/Minres/CoreDSL/wiki/Structure-and-concepts#architectural-state) sections, specific forms of declarations are recognized as [registers](https://github.com/Minres/CoreDSL/wiki/Structure-and-concepts#registers), [address spaces](https://github.com/Minres/CoreDSL/wiki/Structure-and-concepts#address-spaces), [aliases](https://github.com/Minres/CoreDSL/wiki/Structure-and-concepts#aliases) and [parameters](https://github.com/Minres/CoreDSL/wiki/Structure-and-concepts#implementation-parameters-and-constants), based on the presence of storage class specifiers such as `register`, `extern` and `volatile`. These keywords are only valid in the architectural state sections, and prohibited elsewhere in the language.
