To get started with Levure, you will need copies of the LiveCode development environment and the Levure framework.

## Get LiveCode

You can get LiveCode at [livecode.com](http://www.livecode.com). Levure works with all editions of LiveCode 8 and higher, including the free Community Edition.

## Get Levure

You can get the Levure Framework at [https://github.com/trevordevore/levure](https://github.com/trevordevore/levure).

## Install Git

Although git is not required to use Levure, it is highly recommended to take full advantage of the framework.

If you don't have git already installed on your computer, follow these steps:

1. [Download and install the latest version of Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

2. On your computer, open the **Terminal** application.

3. Tell Git your *name*. Type everything after the `$` here:

   ```
   $ git config --global user.name "YOUR NAME"
   ```

4. Tell Git your *email address*.

   ```
   git config --global user.email "YOUR EMAIL ADDRESS"
   ```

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
