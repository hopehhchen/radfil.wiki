The wiki page is for keeping track of the developing process.

## Recently Changed
* The code is now capable of partially taking care of non-standard headers.
* Redundancies in logical conditions are removed.  The code is now capable of dealing with exceptions better.

## To-do
### Urgent and Necessary
* Clean up the distance-related calculations; use `astropy.units` for conversions.
* Clean up `self.padsize`.

### Future
* Change the calculating of distance to base on the wcs transformation (http://docs.astropy.org/en/stable/coordinates/matchsep.html), instead of simply multiplying the number of pixels by the `image scale`.  This will take care of the projection effect.

## Possible Modifications
* Instead of reading in a separate image and header file, is it better to directly take hdu/hdulist/directory pointing to the fits file?