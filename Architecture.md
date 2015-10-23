Out of the box, PDS is decidedly **NOT** MVC.
We tried to make it a bit more manageable

## Models
Our models serve as data abstractions for the sessions.

- [NYU::Libraries::PDS::Session](/NYULibraries/pds-custom/blob/master/lib/NYU/Libraries/PDS/Session.pm)

## Views
We've abstracted all of our views to the [NYULibraries Login app](https://github.com/NYULibraries/login).

## Controllers
Our controllers handle much of the decision making and routing, determining where
a particular user should be redirected.

- [NYU::Libraries::PDS::SessionsController](/NYULibraries/pds-custom/blob/master/lib/NYU/Libraries/PDS/SessionsController.pm)
