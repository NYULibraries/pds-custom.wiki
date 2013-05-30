# NYU PDS Perl Modules Wiki
The NYU PDS Perl Modules aim to integrate NYU authentication mechanisms into PDS.
We use in a modular MVC approach that borrows liberally from the Ruby on Rails paradigm.

For a (NYU centric) PDS overview, check out [this other wiki](/NYULibraries/pds-custom/wiki).

## Shibboleth Integration
We integrate a [custom Shibboleth flow into PDS](wiki/Shibboleth-Integration).

## NYU Aleph Integration


## The New School LDAP Integration


## Models
Our models serve as data abstractions for the various sessions in play.

1. [Shibboleth-Session](wiki/Shibboleth-Session)
2. [PDS-Session](wiki/PDS-Session)

## Controllers
Our controllers handle much of the decision making and routing, determining where 
a particular user should be redirected and/or which forms to render.

1. [Shibboleth-SessionsController](wiki/Shibboleth-SessionsController)
2. [PDS-SessionsController](wiki/PDS-SessionsController)

## Authorizers
We use authorizers to determine the validity of a particular user's session request.

1. [PDS-SessionAuthorizer](wiki/PDS-SessionAuthorizer)
