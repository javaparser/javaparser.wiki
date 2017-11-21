## Support available for comments in the JavaParser

JavaParser can be used in many different ways, therefore different users can need different levels of support for parsing comments.

We identified four typical scenarios:

1. Some users are interested exclusively in the proper Abstract Syntax Tree and not concerned with comments, that is why comments parsing is optional. *** In the current version it is not, but we may make this optional again.

2. Other users could be interested to know which comments are present in a file, without the need to consider their position or the elements they refer to. We do provide a method to collect all the comments which are contained in a node and its children (`Node.getAllContainedComments()`). Calling this method on CompilationUnit gives all the comments in the source file.

3. Others may want some comments attribution, normally at the level of class and methods. Those users can use the method `Node.getComment()` on the element for which they want to retrieve the information. This method returns the comment that is more closely associated to the element (typically a `JavadocComment`), however that doesn't have to be the case. For the details about the algorithm that assigns comments to elements please refer to [[Comments (Attribution)]]

4. Finally, some could be interested in comments attribution at the finer levels. Those users can collect all the comments contained in a method by calling `Node.getAllContainedComments()` on that element, they can retrieve the comment associated to each element (each statement or part of a statement could have comments associated) using `Node.getComment()`. Users can also retrieve the list of comments that were not associated to any statements `Node.getOrphanComments()` on a container like a method or a class.

More demanding users can also tweak the strategy for attributing comments to elements by tweaking the fields `ParserConfiguration.doNotAssignCommentsPreceedingEmptyLines` and `ParserConfiguration.doNotConsiderAnnotationsAsNodeStartForCodeAttribution`

---

## JavaParser支持注释解析

JavaParser可以以很多不同的方式使用，因为不同的用户可能需要不同级别的支持来分析注释。

我们确定了四个典型场景：

1. 一些用户只对正确的抽象语法树感兴趣，而不关心注释，这就是为什么注释解析是可选的。 ***目前的版本不是，但我们可能再次使之可选。

2. 其他用户可能有兴趣知道哪些注释出现在文件中，而不需要考虑他们的位置或他们引用的元素。我们提供了一种方法来收集节点及其子节点中包含的所有注释(`Node.getAllContainedComments()`)。在CompilationUnit上调用这个方法给出源文件中的所有注释。

3. 其他人可能需要注释归属，通常是在类和方法的层面。这些用户可以在他们想要检索信息的元素上使用`Node.getComment()`方法。此方法返回与元素更紧密关联的注释（通常是`JavadocComment`），但不一定如此。有关将注释指定给元素的算法的详细信息，请参阅[[Comments (Attribution)]]。

4. 最后，有些人可能对更高层级的注释归属感兴趣。这些用户可以通过调用该元素上的`Node.getAllContainedComments()`方法来收集其包含的所有注释，他们可以使用`Node.getComment()`检索与每个元素关联的注释（有注释关联的每个语句或语句片段）。用户还可以在像方法或类一样的容器上使用`Node.getOrphanComments()`来获得跟任何语句无关的注释列表。

更高要求的用户还可以通过调整字段`ParserConfiguration.doNotAssignCommentsPreceedingEmptyLines`和`ParserConfiguration.doNotConsiderAnnotationsAsNodeStartForCodeAttribution`来调整将注释归于元素的策略。
