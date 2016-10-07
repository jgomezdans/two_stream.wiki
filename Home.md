# Obtaining and calculating broadband bihemispherical reflectance (BHR) from MODIS data

We will use the MODIS MCD43 family of products. In particular, we will be looking to use the broadband BRDF kernel weights provided in the MCD43A1 product (for VIS and NIR). The BHR is the angular integral of the kernels, and can be numerically approximated as a simple weighted sum:  `1.0*f_iso + 0.189184*f_geo -1.377622*f_vol` (see [this](http://www-modis.bu.edu/brdf/userguide/param.html). We will also need access to the QA information (as this is then used to calculate the uncertainty associated with the BHR, assess snow cover, ...).

The code to do this and to store it in SQLite database is available in `get_albedo.py`. You can either use the script on the command line (needs a bit of editing), or you can put the information on the sites in a file (currently called `fluxnet_sites_set.txt`. The script will check the database (nominally called `albedo.sql`) to see whether the site is available, and if not, it will download the data between the years of 2004 and 2014. The line format for the text file is:

    Site name; Code ; nyears ; lat ; lon ; igbp_lc; investigator_lc

The most relevant parametes are the Site name (the full site name), the site code (e.g. "UK-Nh1") and the lat/lon. The other two fields are to do with land cover.

The `get_albedo.py` script will add the relevant data to the database, and provides a class to query the database and retrieve the previously downloaded data too.

