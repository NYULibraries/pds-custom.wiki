# NYU PDS Perl Modules Wiki
The NYU PDS Perl Modules aim to integrate a [custom Shibboleth flow into PDS](/wiki/Shibboleth-Integration).
We use in a modular MVC approach that borrows liberally from the Ruby on Rails paradigm.

## Models
Our models serve as data abstractions for the various sessions in play.

1. [Shibboleth-Session](/wiki/Shibboleth-Session)
2. [PDS-Session](/wiki/PDS-Session)

## Controllers
Our controllers handle much of the decision making and routing, determining where 
a particular user should be redirected and/or which forms to render.

1. [Shibboleth-SessionsController](/wiki/Shibboleth-SessionsController)
2. [PDS-SessionsController](/wiki/PDS-SessionsController)

## Authorizers
We use authorizers to determine the validity of a particular user's session request.

1. [PDS-SessionAuthorizer](/wiki/PDS-SessionAuthorizer)
