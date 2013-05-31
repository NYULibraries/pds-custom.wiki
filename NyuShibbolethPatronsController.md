# NYU::Libraries::PDS::Controllers::NyuShibbolethPatronsController
A controller for managing the creation and retrieval of Shibboleth patrons

## Attributes
### mode
Mode: passive(default)|active

### session
The Shibboleth::Session for this instance

### idp_url
The Shibboleth Identity Provider URL

### target_url
The URL to which the Shibboleth Identity Provider should redirect the user

## Public Class Methods
### new
Create a new Shibboleth::SessionController instance

## Public Instance Methods
### new_session
Redirect to the Shibboleth Identity Provider in order to create a new Shibboleth::Session
