The wiki page is for keeping track of the developing process.

## Recently Changed
* The code is now capable of partially taking care of non-standard headers.
* Redundancies in logical conditions are removed.  The code is now capable of dealing with exceptions better.
* Padding is now fully handled by `numpy.pad` with its `constant` mode.  This allows a more flexible padding scheme.  See the documentation for `numpy.pad` for more information.
* Add `fil_finder` to the package requirements.
* Remove the order sent to `scipy.interpolate.splprep`, which was not needed if x and y are already ordered (by `curveorder`).
* Modify all masks to be of the boolean type.
* Fix the rounding when using float numbers as array indices.
* All masks are changed to be of the boolean type.
* The `build_profile` is rewritten with new profile extracting functions.  The efficiency is increased by an order of 1 to 2.
* `astropy.modeling` is now used for fitting.  It is more efficient and stable than `lmfit`, with a speed comparable to `scipy.optimize`.
* Due to the increase in efficiency, both the profile is fitted to both models in `fit_profile`.
* `cutdist` is removed and partly replaced by `fitdist`.
* It allows to assign `bgdist` (the range of radial distances used for background removal) from the outside or from the inside.
* It is capable of extracting "no-cutting-no-binning" profiles now.

## To-do
### Urgent and Necessary
* Move all plotting to a plotter object.
* Allow scale-free calculation.  This is critical for application on simulations.

### Secondary
* Change all the physical inputs to allow `astropy.units.Quantity` objects.
* Clean up the distance-related calculations; use `astropy.units` for conversions.  This is done for `distance` and `imgscale`, other related quantities remain to be cleaned.  (Future modification to make the code scale-free might change some of the cleaning.)

### To be discussed.
* When do we suggest padding?
* Change the order (`k`) sent to `scipy.interpolate.splprep`.  `k` = 3 is recommended, and seems to work better for PerB5.  >>> Probably it's because that a higher-order spline follows the original points better.
* Do we expect `fil_finder` to find more than one long path (and return more than one length)?

### Future
* Allow normalization for each cut.
* Change the calculating of distance to base on the wcs transformation (http://docs.astropy.org/en/stable/coordinates/matchsep.html), instead of simply multiplying the number of pixels by the `image scale`.  This will take care of the projection effect.
* Modify the padding to make it capable of dealing with NaNs at the edge of the image.

## Possible Modifications
* Instead of reading in a separate image and header file, is it better to directly take hdu/hdulist/directory pointing to the fits file?

## Progress
* Clean-up
    * `radfil_class.__init__` done. (Feb. 23, 2017)
    * `radfil_class.make_fil_spine` done. (Feb. 23, 2017)
    * `radfil_class.build_profile` done.  (3:52 pm ET, Feb-24-2017)
    * `radfil_class.fit_profile` done. (Feb-26-2017)
    * `radfil_class.plotter` built. (Feb-26-2017)
* Synced with upstream. (5:43 pm ET, Feb-23-2017)