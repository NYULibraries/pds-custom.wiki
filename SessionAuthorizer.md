# NYU::Libraries::PDS::Authorizers::SessionAuthorizer
An authorizer for authorizing PDS sessions in the SessionsController

## Attributes
### aleph_patron
The Aleph patron for this instance

### shibboleth_session
The Shibboleth::Session for this instance

## Public Class Methods
### new
Create a new SessionAuthorizer instance

## Public Instance Methods
### is_authorized
Is there an existing Aleph patron and an authenticated remote session?

### is\_shibboleth\_authorized
Is there an authenticated Shibboleth session?

### is\_aleph_patron\_authorized
Is there an existing Aleph patron?

