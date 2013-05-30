# NYU::Libraries::EZproxy::SessionAuthorizer
An authorizer for authorizing EZproxy sessions

## Attributes
### pds_session
The PDS session

### remote_session
The remote session

### edupersonentitlement

## Public Methods
### new
Create a new EZproxyAuthorizer instance

## Public Instance Methods
### is\_alumni\_authorized
Full authorization requires:
1. either a valid PDS session or an authenticated remote session AND
2. an `edupersonentitlement` is `alum`

### is\_fully\_authorized
Full authorization requires:
1. either a valid PDS session or an authenticated remote session AND
2. the `edupersonentitlement` contains `urn:mace:nyu.edu:entl:lib:eresources`

### is\_partially\_authorized
Partial authorization requires:
1. either a valid PDS session or an authenticated remote session AND
2. the `edupersonentitlement` contains `urn:mace:nyu.edu:entl:lib:partialeresources`

