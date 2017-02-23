The wiki page is for keeping track of the developing process.

## Recently Added
* The code is now capable of partially taking care of non-standard headers.

## To-do
* Change the calculating of distance to base on the wcs transformation (http://docs.astropy.org/en/stable/coordinates/matchsep.html), instead of simply multiplying the number of pixels by the `image scale`.  This will take care of the projection effect.