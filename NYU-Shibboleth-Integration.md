We've implemented a custom NYU Shibboleth integration for our needs.

## Authentication
In the absence of a Shibboleth SP session, the Shibboleth controller passively checks the 
Shibboleth IdP for a session. The target URL is stored in cookie while the IdP check is happening.
If the session is not there and the user is trying to login, they are presented with a login screen,
otherwise they are redirected to whence they came.

## Authorization Attributes
The following attributes are collected from NYU's Shibboleth:

- email
- givenname
- common name
- surname
- uid (NetId)
- aleph_identifier ("N" number)
- entitlements

<!-- ---
Detailed below is the approach to integrating NYU's PDS implementation with the central NYU Shibboleth IdP infrastructure.
The approach includes deployment and configuration of a Shibboleth Native Apache Service Provider (SP) on the host that
serves the PDS application.

Deploying the Shibboleth SP is the recommended approach from Ex Libris as detailed in the PDS Guide.
Note that because PDS includes its own customized Apache HTTP Server and OpenSSL deployments it may be necessary to build the
Shibboleth SP software from source rather than deploying a pre­built binary.
See the later discussion in the section Other Considerations.

Because the NYU PDS deployment simultaneously supports authentication against a central NYU authentication service (the Shibboleth IdP) and
against "local" methods including Aleph and The New School LDAP from a single view or page and does not use a standard PDS flow,
and because of the requirement to change the legacy user experience as little as possible,
one cannot simply follow the instructions for Shibboleth integration provided in the PDS Guide from Ex Libris.

Rather some level of customization to support both authentication flows is necessary.
The design prefers PDS complexity over Shibboleth complexity in the first phase with additional Shibboleth complexity introduced in later phases
to support a fuller single sign-on experience.

## PDS Configuration

### PDS Single Sign-On with Shibboleth
When the user visits a library SSO application she is redirected to a URL of the form

    https://login.library.nyu.edu/pds?func=sso&institute=NYU&calling_system=primo&url=...

Visiting this URL invokes the PDS application and calls the `sso` function.

#### Single Sign-On Configuration
Single Sign-On is configured in the given institute's `conf_table/tab_service` configuration file with

    [LOAD_SSO]
    program=nyu_sso.pl
    [END]

so that the program loaded and run by PDS as part of the `sso` function is `nyu_sso`.

### PDS Login with Shibboleth
When the user clicks "Login" in the BobCat suite she is redirected to a URL of the form

    https://login.library.nyu.edu/pds?func=load­login&institute=NYU&calling_system=primo&url=...

Visiting this URL invokes the PDS application and calls the `login` function.

#### Login Configuration
Login is configured in the given institute's `conf_table/tab_service` configuration file with

    [LOAD_LOGIN]
    program=nyu_login.pl
    params=nyu.conf
    [END]

so that the program loaded and run by PDS as part of the `load­login` function is `nyu_login`.

### NYU Shibboleth PDS Scripts


### PDS Login Screen
That template renders to the page shown below in the diagram and includes two "forms", one for people with a NYU NetID and one for users without.

The "form" for NYU users with a NetID is not actually a form but a visual indicator allowing the user to select (discover) the NYU IdP as the identity provider
to use for authentication.
When the user clicks the logo the browser is directed to the Shibboleth SP session initiator to initiate a new SP session using a standard SAML2 flow.
The URL to which the browser is directed should include the `target=` query parameter with the value being the URL to which the browser should return after authentication.
This is the same URL currently put into the value for the hidden element with name "goto" as detailed above, ie.

`https://login.library.nyu.edu/pds?func=sso&institute=NYU&calling_system=primo&pds_handle=&login_type=active&...`

The standard location for the Shibboleth SP session initiator would be

`https://login.library.nyu.edu/Shibboleth.sso/Login`

so that the URL the browser is sent to after clicking on the logo would be

`https://login.library.nyu.edu/Shibboleth.sso/Login?target=https%3A//login.library.nyu.edu/pds%3Ffunc%3Dsso%26institute%3DNYU%26calling_system%3Dprimo%26pds_handle%3D%26login_type%3Dactive%26...`

When the user clicks on the logo she is sent to the NYU IdP.
If she already has a valid session with the IdP because, for example, she has authenticated within the last two hours,
perhaps as part of visiting home.nyu.edu, then she is silently redirected back to the Shibboleth SP.
At the SP a new session with the SP is created and attributes are the user as asserted by the IdP to the SP are made available in
the Apache HTTP Server environment as detailed above.
After the session is initiated the user is then redirected to the value of the `target` parameter.

If the user does not have a valid session with the NYU IdP, either because it has timed about or because she has not authenticated yet that day,
then the user is presented with the standard NYU IdP login form and is required to authenticate.
After successful authentication she is directed back to the SP, a session with the SP is initiated and attributes are populated,
and again she is directed to the value of the "target" parameter.

### PDS Session Creation After Shibboleth Login
The

The PDS configuration file tab_service.* also includes

    [LOAD_SSO]
    program=nyu_sso.pl
    params=nyu.conf
    [END]

so that again the same nyushib program is invoked.

Since the user just authenticated in this flow the nyushib program this time sees a valid Shibboleth SP session and the user is authenticated to PDS,
attributes are harvested from the Apache environment, and the user is authenticated to PDS and then to BobCat.
The login details for users without a NYU NetID remain the same and the nyushib program should include the same logic as the current opensso program
for handling that flow.

## Other Considerations

### Logout
The Shibboleth Native SP supports a "local" logout mechanism that terminates the active session with the SP.
To active the logout mechanism the browser should be directed to

`https://login.library.nyu.edu/Shibboleth.sso/Logout`

The query parameter `return` with a value of the URL to which the browser should be redirected is normally included.
Note that the Shibboleth SP may be configured to invoke application notification loops during the logout process.

These notification loops may operate through the front channel (via a web browser) or through a direct back channel mechanism directly with the application.
Using the local logout mechanism, its `return` parameter, and the application notification loops should provide for a straightforward integration with the PDS logout flow.
At this time the Shibboleth IdP does not support a mechanism for terminating the session with the IdP
so after a "local" logout the user should be notified in some way that to terminate the session with the NYU IdP she should close her browser.
A future release of the Shibboleth IdP, planned for 2013, is intended to support a mechanism that will allow "logout" at a SP
to then cause the session at the IdP to also be terminated.

### Shibboleth SP Activation
In order for the Shibboleth Native Apache SP module to make available in the Apache environment the attributes and other
information asserted by the IdP about the user the Apache configuration must be adjusted so that the module is considered "active"
for the URL resource, here

`https://login.library.nyu.edu/pds`

Activating the module for a resource while not requiring an active session to access the resource (necessary before the user authenticates)
may be accomplished with an Apache configuration such as

    <Location /pds>
      AuthType shibboleth Require shibboleth
    </Location>

The line `Require shibboleth` indicates to the Shibboleth module that is should be *"active"* for the configured resource or
content but that an active Shibboleth session is not required to initially access the content (this is often referred to as a "lazy session"
approach).
In contrast the line

    ShibRequestSetting requireSession 1

would require an active Shibboleth session be present before any access to the resource,
hence the user would have to authenticate before any access.
This would only be appropriate if the PDS deployment only required NYU access and not access by users without a NYU NetID.

### Building Shibboleth from Source
Because Ex Libris PDS uses its own custom version of Apache HTTP Server and its own version of other standard Apache modules,
including mod_ssl, it will be necessary to compile the Shibboleth Native SP from source rather than using the pre­existing
binaries distributed by the Shibboleth development team.

Since the Shibboleth development team makes available source RPMs for RedHat Linux and its derivatives like CentOS,
we recommend using the source RPMs as a starting point and modifying the build instructions as necessary to compile and link as
appropriate against the Ex Libris Apache distribution.

### High Availability Configurations
If the NYU PDS deployment includes a high availability (HA) configuration with multiple servers responsible for the PDS functionality
then it will be necessary with each of the designs above to include a cookie, most likely provided by a load balancer,
to implement a "sticky" session with the PDS server and its accompanying Shibboleth Native SP.
The Shibboleth SP itself does not provide any mechanism for clustering or high availability,
though other deployment topologies and approaches are possible that assist with an application HA configuration.
By far the simplest approach will be to rely on the load balancer providing sticky sessions with a lifetime long enough to complete
the SAML authentication flow and then rely on the PDS internal SSO mechanism. -->