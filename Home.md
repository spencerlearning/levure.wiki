Levure is an application development framework for LiveCode. The primary goals of Levure are the following:

### A solid foundation for your cross-platform application
The framework provides a solid foundation to build your application upon. It provides the underlying infrastructure you need to create professional-grade applications on Mac, Windows, iOS, and Android platforms. It allows you to focus on making your application unique and valuable instead of spending time working on features common to many applications. Using the framework saves you time and makes you more productive. 

### Github-friendly
The framework is designed for use with version control systems such as Github. Wherever possible scripts and configuration are text based files. LiveCode script-only stack files are used for scripts and YAML (.yml) files are used for configuration.

The only place that traditional LiveCode binary stack files (which are unreadable by Github) are used is for the visual user interface. Once the UI is designed in a binary stack using the LiveCode development environment, the stack script is attached as a behavior. Behaviors are stored as script-only stack files in a behaviors folder alongside the binary stack. A reference to the name and path of the script-only behavior stack is assigned to the stackFiles property of the binary stack. This enables the script-only stack file to be automatically used as a behavior when the binary stack is opened.

The framework allows you to easily use Github to develop your own application, and to take advantage of the version control, collaboration, and documentation features that Github provides.

### Lightweight and extensible
The framework has a minimal amount of code for loading, managing, and packaging your application. Common functionality is added flexibly via libraries and helpers.
