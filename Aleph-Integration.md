We've implemented a custom Aleph integration for our needs.
The Aleph integration is composed of two parts, authentication and a gathering of Aleph attributes used
by calling applications to make authorization decisions.

## Authentication
For authentication, we make a BorAuth X-Service call.

- _BorAuth X-Service Call_
  This X-Service takes a user ID (in our case the "N" number) and verification
  password and provides an error message if the verification is incorrect.

  We also grab the attributes from the BorAuth X-Service call.

## Attributes
To get the Aleph attributes that enable calling systems to make authorization
decisions, we use two methods: a flat file lookup and, failing a hit in the flat
file, a call the BorInfo X-Service

- _Flat File Lookup_
  
  In order to save an HTTP call, we first try to load the user from a tab 
  delimited file built thrice daily on the PDS servers.
  Currently this file is only built from Aleph production data, but we hope to
  one day have it built from the Aleph staging environment in the development
  PDS environment and Aleph production in the production PDS environment.

  The flat file is built every 3 hours starting at midnight.

- _BorInfo X-Service Call_

  In the absence of a hit in the flat file, we make a call to the BorInfo X-Service to retrieve
  the Aleph attributes.

  __DANGER, DANGER__: A big __gotcha__ regarding the BorInfo X-Service call is that this Aleph API
  doesn't allow for the specification of sublibrary.
  What this means is that in the rare case that the user isn't in the flat file,
  permissions for ILL will most likely be incorrect. This is because, in our implementation
  ILL permissions are stored in the BOBST sublibrary but the BorInfo X-Service doesn't let us 
