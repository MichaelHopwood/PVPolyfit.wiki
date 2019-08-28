PVPolyfit's Developer Area
==========================

Documentation for each version of PVPolyfit will be linked below. A small description of each update is included as well.


**Suggestions for Improvement if Bad Performance**

If you aren't receiving the results you'd like, try applying the following:
* Decrease model frequency (i.e. inputted dataframes should be interpolated every 10 minutes or higher)
* Examine dataframes for faulty data (flatlining, not-reporting, out-of-range, etc.)
* Decrease the max_num_clusters parameter

**Version Documentation**


**Versions 1-4:**
* Initial pushes. 
* Any number of inputs, xs, allowed.
* Choices for alternative kernels pushed.

**Version 5:**
* Option to exclude Current, GHI, and pvlib_GHI by excluding preprocessing and using alternative means of clustering.
