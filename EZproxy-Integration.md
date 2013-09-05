We integrate with EZproxy.

If a user has an 
[eresources entitlement](/NYULibraries/pds-custom/blob/master/lib/NYU/Libraries/PDS/SessionsController.pm#L111),
we create a ticket to log her into EZproxy and send her there.

If not, we send her to a page telling her that she is
[unauthorized](http://library.nyu.edu/errors/ezproxy-library-nyu-edu/login.html).
