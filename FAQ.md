### Frequently Asked Questions

Q: Methods who return lists will always return null if there is no element in the list? 

A: No, they _could_ return null or they could return an empty list. JavaParser tries not to initialize empty lists. It will be needed to check if it is null when accessing the getter. To initialize a list is necessary to call the setter method with a instance of a List. This may change, check [this issue](https://github.com/javaparser/javaparser/issues/54)

Q: Can we get the newest features in the Maven central repo, please?

A: Yes; [How to create a release on Central Repository](https://github.com/javaparser/javaparser/wiki/Releases)

Q: Can I check the status of the latest build?
 
A: [The build server](https://travis-ci.org/javaparser/javaparser)