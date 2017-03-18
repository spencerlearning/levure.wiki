Here are answers to some frequent application configuration questions.

* [How do I password protect my application stacks when deploying?](#how-do-i-password-protect-my-application-stacks-when-deploying)

## How do I password protect my application stacks when deploying?

LiveCode allows you to set the password property of a stack in order to encrypt the scripts. While this is a useful feature it can be troublesome to password protect your stacks during development.

The Levure framework enables you to specify a password that will only be applied to stacks when you deploy standalones or updates. This provides the benefit of password protection without the inconvenience of having to enter the password for stacks each time you open them in the Revolution IDE during development.