# NYU PDS Custom Modules Wiki
The NYU PDS Custom Modules aim to integrate NYU authentication mechanisms into PDS.
We use in a modular MVC approach that borrows liberally from the Ruby on Rails paradigm.

For a (NYU centric) PDS overview, check out [this other wiki](/NYULibraries/pds/wiki).

## Custom Integrations
We have implemented several custom integrations into PDS which override default PDS mechanisms
to provide our desired functionality.

### NYU Shibboleth Integration
We integrate a [custom NYU Shibboleth authentication/authorization flow](wiki/NYU-Shibboleth-Integration) into PDS.

### Aleph Integration
We incorporate a [custom Aleph authentication mechanism](wiki/Aleph-Integration) into PDS.

### The New School LDAP Integration
We incorporate a [custom New School authentication mechanism](wiki/New-School-LDAP-Integration) into PDS.

### EZproxy Integration
We incorporate [EZproxy authorization](wiki/EZproxy-Integration) into PDS.

### EZBorrow Integration
We incorporate [EZBorrow authorization](wiki/EZBorrow-Integration) into PDS.

## MVC
Out of the box, PDS is decidedly **NOT** MVC.
We tried to make it a bit more manageable 

### Models
Our models serve as data abstractions for the sessions and identities.
Identities include NYU Shibboleth, New School LDAP and Aleph.

1. [NYU::Libraries::PDS::Session](/NYULibraries/pds-custom/blob/master/lib/NYU/Libraries/PDS/Session.pm)
2. [NYU::Libraries::PDS::Identities::NyuShibboleth](/NYULibraries/pds-custom/blob/master/lib/NYU/Libraries/PDS/Identities/NyuShibboleth.pm)
3. [NYU::Libraries::PDS::Identities::Aleph](/NYULibraries/pds-custom/blob/master/lib/NYU/Libraries/PDS/Identities/Aleph.pm)
4. [NYU::Libraries::PDS::Identities::NsLdap](/NYULibraries/pds-custom/blob/master/lib/NYU/Libraries/PDS/Identities/NsLdap.pm)

### Views
We made PDS a [Compass project](http://compass-style.org/), 
leverage the [NYU Libraries shared assets](/NYULibraries/nyulibraries_assets), 
template using [{{mustache}}](http://mustache.github.io/), script with [CoffeeScript](http://coffeescript.org/),
and bind it all together with [barnabyalter's glue gem](/barnabyalter/microservice_precompiler).

We're pretty psyched about how this all works. Some relevant code:

1. [Views](/NYULibraries/pds-custom/blob/master/lib/NYU/Libraries/PDS/Views)
2. [Mustache Templates](/NYULibraries/pds-custom/blob/master/templates)
3. [Assets](/NYULibraries/pds-custom/blob/master/assets)
3. [Compilation](/NYULibraries/pds-custom/blob/master/config/compile.rb)

### Controllers
Our controllers handle much of the decision making and routing, determining where 
a particular user should be redirected and/or which forms to render.

1. [NYU::Libraries::PDS::SessionsController](/NYULibraries/pds-custom/blob/master/lib/NYU/Libraries/PDS/SessionsController.pm)
2. [NYU::Libraries::PDS::IdentitiesControllers::NyuShibbolethController](/NYULibraries/pds-custom/blob/master/lib/NYU/Libraries/PDS/IdentitiesControllers/NyuShibbolethIdentitiesController.pm)
3. [NYU::Libraries::PDS::IdentitiesControllers::AlephController](/NYULibraries/pds-custom/blob/master/lib/NYU/Libraries/PDS/IdentitiesControllers/AlephIdentitiesController.pm)
4. [NYU::Libraries::PDS::IdentitiesControllers::NsLdapController](/NYULibraries/pds-custom/blob/master/lib/NYU/Libraries/PDS/IdentitiesControllers/NsLdapIdentitiesController.pm)

## Custom Configuration for NYU
The NYU configuration is mostly specified in in a config file in the main PDS repository
[nyu.conf](/NYULibraries/pds/tree/master/config/pds/nyu.conf).

There is a [convenience method](/NYULibraries/pds-custom/blob/master/lib/NYU/Libraries/Util.pm#L39)
in the NYU PDS Perl Modules' `NYU::Libraries:Util` for parsing this file to a configuration hash.

