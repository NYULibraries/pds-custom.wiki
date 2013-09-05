Out of the box, PDS is decidedly **NOT** MVC.
We tried to make it a bit more manageable 

## Models
Our models serve as data abstractions for the sessions and identities.
Identities include NYU Shibboleth, New School LDAP and Aleph.

1. [NYU::Libraries::PDS::Session](/NYULibraries/pds-custom/blob/master/lib/NYU/Libraries/PDS/Session.pm)
2. [NYU::Libraries::PDS::Identities::NyuShibboleth](/NYULibraries/pds-custom/blob/master/lib/NYU/Libraries/PDS/Identities/NyuShibboleth.pm)
3. [NYU::Libraries::PDS::Identities::Aleph](/NYULibraries/pds-custom/blob/master/lib/NYU/Libraries/PDS/Identities/Aleph.pm)
4. [NYU::Libraries::PDS::Identities::NsLdap](/NYULibraries/pds-custom/blob/master/lib/NYU/Libraries/PDS/Identities/NsLdap.pm)

## Views
Our PDS customization is a [Compass project](http://compass-style.org/), 
leverages the [NYU Libraries shared assets](/NYULibraries/nyulibraries_assets), 
templates using [{{mustache}}](http://mustache.github.io/), 
scripts via [CoffeeScript](http://coffeescript.org/),
and binds it all together with [barnabyalter's glue gem](/barnabyalter/microservice_precompiler).

We're pretty psyched about how this all works. Some relevant code:

1. [Views](/NYULibraries/pds-custom/blob/master/lib/NYU/Libraries/PDS/Views)
2. [Mustache Templates](/NYULibraries/pds-custom/blob/master/templates)
3. [Assets](/NYULibraries/pds-custom/blob/master/assets)
3. [Compilation](/NYULibraries/pds-custom/blob/master/config/compile.rb)

__NOTE:__ We redirect via JavaScript, cuz there's a 
[bug](http://stackoverflow.com/questions/1144894/safari-doesnt-set-cookie-but-ie-ff-does) in 
[Safari](https://bugs.webkit.org/show_bug.cgi?id=3512) that doesn't let you send
a redirect header AND a cookie header.

## Controllers
Our controllers handle much of the decision making and routing, determining where 
a particular user should be redirected and/or which forms to render.

1. [NYU::Libraries::PDS::SessionsController](/NYULibraries/pds-custom/blob/master/lib/NYU/Libraries/PDS/SessionsController.pm)
2. [NYU::Libraries::PDS::IdentitiesControllers::NyuShibbolethController](/NYULibraries/pds-custom/blob/master/lib/NYU/Libraries/PDS/IdentitiesControllers/NyuShibbolethIdentitiesController.pm)
3. [NYU::Libraries::PDS::IdentitiesControllers::AlephController](/NYULibraries/pds-custom/blob/master/lib/NYU/Libraries/PDS/IdentitiesControllers/AlephIdentitiesController.pm)
4. [NYU::Libraries::PDS::IdentitiesControllers::NsLdapController](/NYULibraries/pds-custom/blob/master/lib/NYU/Libraries/PDS/IdentitiesControllers/NsLdapIdentitiesController.pm)
