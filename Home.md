Levure is an application development framework for LiveCode. The primary goals of Levure are the following:

### A solid foundation for your cross-platform application
The framework provides a solid foundation to build your application upon. It provides the underlying infrastructure you need to create professional-grade applications on Mac, Windows, iOS, and Android platforms. It allows you to focus on making your application unique and valuable instead of spending time working on features common to many applications. Using the framework saves you time and makes you more productive. 

### Github-friendly
The framework is designed for use with version control systems such as Github. Wherever possible scripts and configuration are text based files. LiveCode script-only stack files are used for scripts and YAML (.yml) files are used for configuration.

The only place that traditional LiveCode binary stack files (which are unreadable by Github) are used is for the visual user interface. Once the UI is designed in a binary stack using the LiveCode development environment, the stack script is attached as a behavior. Behaviors are stored as script-only stack files in a behaviors folder alongside the binary stack. A reference to the name and path of the script-only behavior stack is assigned to the stackfiles property of the binary stack. This enables the script-only stack file to be automatically used as a behavior when the binary stack is opened.

The framework allows you to easily use Github to develop your own application, and to take advantage of the version control, collaboration, and documentation features that Github provides.

### Lightweight and extensible
The framework has a minimal amount of code for loading, managing, and packaging your application. Common functionality is added flexibly via libraries and helpers.

To get started with Levure, you will need copies of the LiveCode development environment and the Levure framework.

## Where to get LiveCode

You can get LiveCode at [livecode.com](http://www.livecode.com). Levure works with all editions of LiveCode 8 and higher, including the free Community Edition.

## Where to get Levure

You can get the Levure Framework at [https://github.com/trevordevore/levure](https://github.com/trevordevore/levure).

## Try out the Levure sample application

1. Open the `sample_app/standalone.livecode` stack in LiveCode 8+. The `framework/levureFramework.livecodescript` stack is a behavior of this stack.
2. Switch to the browser tool and click on the `Open Application` button.
3. The `MyApp` stack should open up and display some information in a field.

The `MyApp` stack shows how to use behaviors for the stack scripts. The app also loads a library that the stack uses.

## Include levure as a git project submodule (optional)

If you are using git to manage your application then you can include the `levure` project as a submodule.
```
git submodule add https://github.com/trevordevore/levure.git levure
```
