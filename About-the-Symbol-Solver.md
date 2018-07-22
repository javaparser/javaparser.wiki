# History

The symbol solver was born as a separate project, to be used with JavaParser without changing the JavaParser API.
The main use case was considering specific expressions and method calls and "resolving" them. For example, given a reference understanding to what is what referring to and its type. 

# Resolution strategy

Because of this use case the symbol solver does not proceed from top to bottom as a compiler would do, instead it looks for the context around the reference we are trying to solve and if it cannot find an answer it moves up, to a broader scope. For example, given a reference to a name "foo" it will first look among the local variables, then among the parameters of the methods containing the reference, then among the fields of the class holding the method and so on.

# 