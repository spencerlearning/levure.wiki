Levure is an application development framework for LiveCode. The primary goals of Levure are the following:

### Provide a solid foundation
The framework provides a solid foundation to build your application upon. It provides the underlying infrastructure you need for creating professional-grade applications on Mac, Windows, iOS, and Android platforms. This allows you to focus on making your application unique and valuable instead of spending time working on features common to many applications. Using the framework saves you time and makes you more productive. 

### Support Github and other version control
The framework is designed for use with version control systems such as Github. Wherever possible configuration and scripts are text based files. While developers can take advantage of the efficiency of traditional LiveCode binary stack files for the UI, almost all of the scripts should be handled via behaviors. Behaviors are stored as script only stacks in a behaviors folder alongside the binary stack. Each script only behavior stack is assigned to the stackfiles property of the binary stack so that the engine automatically finds them when the binary stack is opened.
If the LiveCode engine supports a version control friendly version of stacks with UI in the future then the framework will seamlessly support it.

### Lightweight
The framework has a minimal amount of code for loading, managing, and packaging your application. Common functionality is added flexibly via libraries and helpers.

