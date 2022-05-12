## What is OAuth?
`OAuth` (Open Authorization) is an open standard for access delegation, commonly used as a way for internet users to grant websites or applications access to their information on other websites but without giving them the passwords.\
This mechanism is used by companies such as Amazon, Google, Facebook and etc. to permit the users to share information about their accounts with third-party applications or websites.

## How to implement?
### Passport Library
`Passport` is the most popular node.js authentication library, well-known by the community and successfully used in many production applications.\
It can be seen as a mini framework in itself - it abstracts the authentication process into a few basic steps that you customize based on the strategy you're implementing.\
At a high level, Passport executes a series of steps to:
* Authenticate a user by `verifying` their "credentials" (such as username/password, JSON Web Token (JWT), or identity token from an Identity Provider)
* Manage `authenticated state` (by issuing a portable token, such as a JWT, or creating an Express session)
* Attach information about the authenticated `user` to the `Request` object for further use in route handlers

### Passport Strategy
Passport has a rich ecosystem of `strategies` that implement various authentication mechanisms. ([see list of all strategies.](http://www.passportjs.org/))\
In this project, we choose [`passport-oauth2`](http://www.passportjs.org/packages/passport-oauth2/) strategy.

### Guards
A `guard` is a class annotated with the `@Injectable()` decorator, which implements the `CanActivate` interface.\
Guards have a `single` responsibility. They determine whether a given `request` will be handled by the `route handler` or not, depending on certain conditions (like permissions, roles, ACLs, etc.) present at run-time. This is often referred to as authorization. 


