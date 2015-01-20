## Support is available for comments in the JavaParser

JavaParser can be used in many different ways, therefore different users can need different levels of support for parsing comments.

We identified four typical scenarios:

1. Some users are interested exclusively in the proper Abstract Syntax Tree and not concerned with comments, that is why comments parsing is optional. For example invoking the method [parse(final InputStream in, final String encoding, boolean considerComments)](http://matozoid.github.io/javaparser/javadoc-current/japa/parser/JavaParser.html#parse(java.io.File,%20java.lang.String,%20boolean)) the last parameter specifies whether or not comments should be parsed.

2. Other users could be interested to know which comments are present in a file, without the need to consider their position or the elements they refer to. We do provide a method to collect all the comments which are contained in a node and its children ([Node.getAllContainedComments()](http://matozoid.github.io/javaparser/javadoc-current/japa/parser/ast/Node.html#getAllContainedComments())). Calling this method on CompilationUnit gives all the comments in the source file.

3. Others may want some comments attribution, normally at the level of class and methods. Those users can use the method [Node.getComment()](http://matozoid.github.io/javaparser/javadoc-current/japa/parser/ast/Node.html#getComment()) on the element for which they want to retrieve the information. This method returns the comment that is more closely associated to the element (typically a [JavadocComment](http://matozoid.github.io/javaparser/javadoc-current/japa/parser/ast/comments/JavadocComment.html)), however that doesn't have to be the case. For the details about the algorithm that assigns comments to elements please refer to this [page](https://github.com/matozoid/javaparser/wiki/Comments-Attribution:-how-comments-get-assigned-to-specific-elements).

4. Finally, some could be interested in comments attribution at the finer levels. Those users can collect all the comments contained in a method by calling [Node.getAllContainedComments()](http://matozoid.github.io/javaparser/javadoc-current/japa/parser/ast/Node.html#getAllContainedComments()) on that element, they can retrieve the comment associated to each element (each statement or part of a statement could have comments associated) using [Node.getComment()](http://matozoid.github.io/javaparser/javadoc-current/japa/parser/ast/Node.html#getComment()). Users can also retrieve the list of comments that were not associated to any statements [Node.getOrphanComments()](http://matozoid.github.io/javaparser/javadoc-current/japa/parser/ast/Node.html#getOrphanComments()) on a container like a method or a class.


More demanding users can also tweak the strategy for attributing comments to elements by using [JavaParser.setDoNotAssignCommentsPreceedingEmptyLines(boolean)](http://matozoid.github.io/javaparser/javadoc-current/japa/parser/JavaParser.html#setDoNotAssignCommentsPreceedingEmptyLines(boolean)) and setDoNotConsiderAnnotationsAsNodeStartForCodeAttribution(boolean doNotConsiderAnnotationsAsNodeStartForCodeAttribution) (Javadoc not available: we need to regenerate Javadoc). In the future we could add more tweaks.


