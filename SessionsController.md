# NYU::Libraries::PDS::SessionsController
A controller for managing the creation of PDS sessions

**Note**: Setting Cookies doesn't work in his controller since PDS already sent `HTTP headers` in `pds_main` (text/html).
          That's why we need to do it all through javascript in the views.

## Attributes
### configuration

### institute

### pds_handle

### calling_system

### target_url

### session_authorizer
The PDS::SessionAuthorizer for this instance

### aleph_patron
The Aleph patron for this instance

### shibboleth_user
The user associated with the Shibboleth::Session returned as a hash

### shibboleth_session
The Shibboleth::Session for this instance

### shibboleth\_session\_controller
The Shibboleth::SessionController for this instance

## Public Class Methods
### new
Create a new PDS::SessionController instance

## Public Instance Methods
### create_session
Create a new PDS session and redirect to target URL

### new_session
Present a form to the user to create a new PDS session, unless in passive mode.

### goto_target
Redirect to the target URL.

### passively_test
Set's `passively_tested` cookie with the `target_url`
and calls Shibboleth::SessionController#new_session

### is_authorized
Returns the authorizer's is_authorized instance method.

### is\_shibboleth\_authorized
Returns the authorizer's is\_shibboleth\_authorized instance method.

### is\_passively\_tested
Has the IdP already been passively tested for this session?
