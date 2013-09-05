We integrate with EZBorrow.

If a user has an 
[approved EZBorrow status](/NYULibraries/pds-custom/blob/master/lib/NYU/Libraries/PDS/SessionsController.pm#L65),
we create a PDS session and send her to EZBorrow.

If not, we send her to a page telling her that she is
[unauthorized](http://library.nyu.edu/errors/ezborrow-library-nyu-edu/login.html).
