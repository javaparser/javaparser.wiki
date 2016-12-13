The main goals for the future are...

- Implement lexical preservation, or in other words: make it possible to output java files with the formatting of the input java files.

Originally Proposed in this [Issue](https://github.com/javaparser/javaparser/issues/115) 

- Introduce NoopVoidVisitor and NoopGenericVisitor

- Add a Checks class (that takes a reporter)
  - Implement no-cost semantic checks
    - Modifiers coherence
    - ...
  - Extract checks currently made inside the grammar (so that people can use them to check hand-created nodes)
    - Call the checks from the grammar
  - Implement a check(Node) (that uses a noop void visitor)
  - Implement a deepCheck(Node) (that uses a scanner void visitor)

- Lexical preservation
  - Introduce Lexeme class (begin and end position, kind, image)
  - Replace the four position integers in Node with a first and last Lexeme
  - Replace the constructor of AST node accordingly
  - Adapt the grammar to use the new constructors
    (All this is similar to what I've done in grammar-work)

- Grammar enhancements
  - No conditionals as left-hand side of assignements – #109 

