# NYU PDS Perl Modules Wiki
The NYU PDS Perl Modules aim to integrate NYU authentication mechanisms into PDS.
We use in a modular MVC approach that borrows liberally from the Ruby on Rails paradigm.

For a (NYU centric) PDS overview, check out [this other wiki](/NYULibraries/pds/wiki).

## NYU Configuration
The NYU configuration is mostly specified in in a config file in the main PDS repository
[nyu.conf](/NYULibraries/pds/tree/master/conf_table/nyu.conf).

There is a [convenience method](/NYULibraries/pds-custom/blob/master/lib/NYU/Libraries/Util.pm#L20)
in the NYU PDS Perl Modules' `NYU::Libraries:Util` for parsing this file to a configuration hash.

## Shibboleth Integration
We integrate a [custom Shibboleth authentication/authorization flow](wiki/Shibboleth-Integration) into PDS.

## Aleph Integration
We also incorporate a [custom Aleph authentication mechanism](wiki/Aleph-Integration) into PDS.

## The New School LDAP Integration
We also incorporate a [custom New School authentication mechanism](wiki/NS-LDAP-Integration) into PDS.

## Models
Our models serve as data abstractions for the various sessions in play, 
Aleph patron and New School LDAP patron.

1. [NYU::Libraries::PDS::Models::Session](wiki/Session)
2. [NYU::Libraries::PDS::Models::NyuShibbolethPatron](wiki/NyuShibbolethPatron)
3. [NYU::Libraries::PDS::Models::AlephPatron](wiki/AlephPatron)
4. [NYU::Libraries::PDS::Models::NsLdapPatron](wiki/NsLdapPatron)

## Controllers
Our controllers handle much of the decision making and routing, determining where 
a particular user should be redirected and/or which forms to render.

1. [NYU::Libraries::PDS::Controllers::SessionsController](wiki/SessionsController)
2. [NYU::Libraries::PDS::Controllers::NyuShibbolethPatronsController](wiki/NyuShibbolethPatronsController)
3. [NYU::Libraries::PDS::Controllers::AlephPatronsController](wiki/AlephPatronsController)
4. [NYU::Libraries::PDS::Controllers::NsLdapPatronsController](wiki/NsLdapPatronsController)

## Authorizers
We use authorizers to determine the validity of a particular user's session request.

1. [NYU::Libraries::PDS::Authorizers::SessionAuthorizer](wiki/SessionAuthorizer)
2. [NYU::Libraries::PDS::Authorizers::NyuShibbolethPatronAuthorizer](wiki/NyuShibbolethPatronAuthorizer)
3. [NYU::Libraries::PDS::Authorizers::AlephPatronAuthorizer](wiki/AlephPatronAuthorizer)
4. [NYU::Libraries::PDS::Authorizers::NsLdapPatronAuthorizer](wiki/NsLdapPatronAuthorizer)
