We've implemented a custom New School LDAP integration for our needs.

## Authentication
Binds to the New Schools LDAP directory with a special user and checks the password.

## Authorization Attributes
The following attributes are collected from the New School's LDAP directory:

- email
- givenname
- common name
- surname
- uid (NetId)
- aleph_identifier ("N" number)
- role
