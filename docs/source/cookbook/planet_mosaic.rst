Planet mosaic
=============
*Create a composite dataset from Planet images taken at different times*

Overview
--------

A mosaic is a combination of spatially overlapping images into a single image. The SEPAL recipe for Planet mosaics allows you to combine Planet images acquired over a period of time into one cloud-free composite within any area of interest (AOI), which can then be used in subsequent analysis, such as land cover classification.

Planet imagery has a very high spatial resolution (about 3 m for daily imagery and about 4.8 m for basemaps), with four spectral bands: **blue**, **green**, **red** and **near-infrared** (NIR). SEPAL can build the mosaic from the Planet data you have access to in Google Earth Engine (GEE):

-   **Custom basemaps**: Planet basemap collections (composites of Planet scenes).
-   **Daily imagery**: individual Planet scenes.

A third source, **NICFI basemaps**, gave free access to the monthly (or six-monthly) Planet composites of the tropics made available by Norway's International Climate and Forests Initiative (NICFI), but it can no longer be used (see the warning below).

.. warning::

    The `NICFI Satellite Data Program ended <https://www.nicfi.no/?p=16664>`__ on 23 January 2025, and free access to the NICFI Planet basemaps was discontinued at the end of March 2025. The :guilabel:`NICFI basemaps` option is still displayed in SEPAL, but you will need your own Planet data in GEE (:guilabel:`Custom basemaps` or :guilabel:`Daily imagery`) to build a Planet mosaic.

For every pixel, SEPAL masks the clouds and cloud shadows of each image, then keeps the **median** value of the remaining observations within the selected dates. The masking can be adjusted in the recipe options.

.. thumbnail:: ../_images/cookbook/planet_mosaic/time-series.png
    :group: planet-mosaic-recipe
    :title: A time series of Planet imagery ready to be mosaicked

.. attention::

    You won't be able to retrieve images if your SEPAL and Google Earth Engine (GEE) accounts are not connected. For more information, go to :doc:`../setup/gee`.

    You also need access to Planet data in your GEE account.

Start
-----

To create a new Planet mosaic, go to the :btn:`<fa-solid fa-globe>` **Process** section and select :btn:`<fa-solid fa-plus> Add recipe`. In the **Create recipe** list that opens, select **Planet mosaic**.

.. thumbnail:: ../_images/cookbook/planet_mosaic/sepal_recipes.png
    :group: planet-mosaic-recipe
    :title: The Planet mosaic recipe in the Create recipe list

Once the **Planet mosaic** recipe is selected, SEPAL will display the recipe process in a new tab. The first step is to change the name of the recipe. This name will be used to identify your files and recipes in SEPAL folders. Use the best-suited convention for your needs. Simply double-click the tab (see **1** in the image below) and write a new name. It defaults to :code:`Planet_mosaic_<creation date>_<creation time>` (e.g. :code:`Planet_mosaic_2026-12-01_14-18-05`).

.. note::

    The SEPAL team recommends using the following naming convention: :code:`<aoi name>_<dates>_<measure>`.

.. thumbnail:: ../_images/cookbook/planet_mosaic/landing.png
    :group: planet-mosaic-recipe
    :title: The landing page of the Planet mosaic recipe

Parameters
----------

When a new recipe opens, the **Area of interest** window is displayed in the lower-right corner (see **2** in the image above). To its right, four tabs are available, which allow you to customize the mosaic to your needs:

-   :guilabel:`AOI`: area of interest
-   :guilabel:`DAT`: dates of the mosaic
-   :guilabel:`SRC`: source of the Planet imagery
-   :guilabel:`OPT`: cloud and shadow masking options

When you create a new recipe, SEPAL guides you through the first three panels (:guilabel:`AOI`, :guilabel:`DAT` and :guilabel:`SRC`): select :guilabel:`Next` to move to the following panel, :guilabel:`Back` to return to the previous one, and :guilabel:`Done` in the last one. Afterwards, select a tab to open the corresponding panel. Each panel is described in the following sections.

AOI selection
^^^^^^^^^^^^^

The data exported by the recipe will be generated from within the bounds of the AOI. There are five ways to select the AOI, listed in the **Area of interest** panel:

-   :guilabel:`Select country/province` (administrative boundaries)
-   :guilabel:`Select from EE Table` (GEE tables)
-   :guilabel:`From asset or recipe` (the area covered by a GEE image asset or another SEPAL recipe)
-   :guilabel:`From GeoID` (a location registered with the Open Foris GeoID service)
-   :guilabel:`Draw a polygon` (drawn polygons)

They are extensively described in our documentation. For more information, read :doc:`../feature/aoi_selector`.

Dates
^^^^^

In the :guilabel:`DAT` tab, select the time frame of the mosaic with a **From date** and a **To date**. Every Planet image acquired within this period will be used to build the mosaic.

By default, the period runs from 1 January of the current year to today. Dates can be selected from 1 April 2013 onward, and the **To date** must be after the **From date**.

.. thumbnail:: ../_images/cookbook/planet_mosaic/date.png
    :title: The **Dates** panel
    :group: planet-mosaic-recipe

.. note::

    Basemaps are composites covering a fixed period (e.g. one month). Choose a period that covers several basemaps; otherwise, the mosaic will be built from a single basemap.

Sources
^^^^^^^

In the :guilabel:`SRC` tab, select the Planet data used to build the mosaic under :guilabel:`Collection type`:

-   :guilabel:`NICFI basemaps`: the NICFI Planet basemaps (level 1 composites) for Africa, Asia and the Americas. This is the default, and no asset needs to be entered. As the NICFI program has ended, this option no longer gives access to the basemaps (see the warning in `Overview`_).
-   :guilabel:`Custom basemaps`: another collection of Planet basemaps (level 1 composites).
-   :guilabel:`Daily imagery`: a collection of daily Planet scenes (level 2 imagery).

For :guilabel:`Custom basemaps` and :guilabel:`Daily imagery`, enter the **Earth Engine asset ID** of the collection in GEE. The asset must be an :code:`ImageCollection` that your GEE account can read.

.. thumbnail:: ../_images/cookbook/planet_mosaic/sources_custom.png
    :title: The **Sources** panel with :guilabel:`Custom basemaps` selected
    :group: planet-mosaic-recipe

.. attention::

    The :guilabel:`Custom basemaps` and :guilabel:`Daily imagery` options require Planet data delivered to GEE through your own Planet subscription.

For daily imagery, SEPAL first removes the pixels flagged by Planet as cloud, cloud shadow, haze or snow in the usable data mask (UDM) delivered with each scene.

Options
^^^^^^^

In the :guilabel:`OPT` tab, you can adjust how clouds and cloud shadows are masked before the images are combined. Changing these options is not mandatory: Planet basemaps are already cloud-free composites, and the default values are suitable in most cases.

.. thumbnail:: ../_images/cookbook/planet_mosaic/options.png
    :title: The **Options** panel (:guilabel:`Histogram matching` is only shown for :guilabel:`Daily imagery`)
    :group: planet-mosaic-recipe

Histogram matching
""""""""""""""""""

This option is only displayed when :guilabel:`Daily imagery` is selected in the :guilabel:`SRC` tab. When :guilabel:`Enabled`, SEPAL normalizes every daily image against a Landsat reference image of the same area and time of year before combining them. This significantly improves the overall consistency of the mosaic and reduces noise, but slows down processing and can cause some details to be lost. The default is :guilabel:`Disabled`.

Cloud masking
"""""""""""""

SEPAL computes a cloud score for every pixel of every image, based on its brightness in the visible and near-infrared bands. Pixels with a high cloud score are removed before the images are combined. The higher the value of the slider, the more pixels are considered cloudy and removed; at **0%**, no additional clouds are removed. The default is **85%**.

Cloud shadow masking
""""""""""""""""""""

SEPAL compares the brightness of every pixel with the median brightness of that pixel over the period. Pixels that are much darker than usual are considered cloud shadows and removed. The higher the value of the slider, the more pixels are removed; at **0%**, no additional shadows are removed. The default is **60%**.

.. note::

    Cloud shadow masking is not applied to :guilabel:`Daily imagery` when :guilabel:`Histogram matching` is :guilabel:`Disabled`. In that case, only the Planet usable data mask and the cloud masking are used.

Cloud buffering
"""""""""""""""

-   :guilabel:`None`: only mask the clouds. It might leave hazy pixels around masked clouds, but will minimize the amount of masked pixels in the mosaic. This is the default.
-   :guilabel:`Moderate`: mask an additional 120 m around each larger cloud. This helps prevent hazy pixels at the border of clouds from being included in the mosaic.
-   :guilabel:`Aggressive`: mask an additional 600 m around each larger cloud. This helps prevent hazy pixels at the border of clouds from being included in the mosaic.

Analysis
--------

Once all of the parameters have been set, the mosaic is rendered on the fly on the map. To change how it is displayed, select a visualization in the **Bands** list of the recipe layer (see the first image below). The following visualizations are available (for more information, see :doc:`../feature/visualization`):

-   Band combinations: :code:`red, green, blue` (natural color) and :code:`nir, red, green` (false color)
-   Indexes: :code:`ndvi`, :code:`ndwi`, :code:`evi`, :code:`evi2`, :code:`savi` and :code:`kndvi`

.. thumbnail:: ../_images/cookbook/planet_mosaic/mosaic_rgb.png
    :title: The mosaic displayed with the red, green and blue bands
    :group: planet-mosaic-recipe
    :width: 49%

.. thumbnail:: ../_images/cookbook/planet_mosaic/mosaic_nrg.png
    :title: The mosaic displayed with the near-infrared (NIR), red and green bands
    :group: planet-mosaic-recipe
    :width: 49%

.. thumbnail:: ../_images/cookbook/planet_mosaic/mosaic_ndvi.png
    :title: The mosaic displayed with the NDVI in false colors
    :group: planet-mosaic-recipe
    :width: 49%

.. thumbnail:: ../_images/cookbook/planet_mosaic/mosaic_savi.png
    :title: The mosaic displayed with the soil-adjusted vegetation index (SAVI) in false colors
    :group: planet-mosaic-recipe
    :width: 49%

Retrieve
--------

.. important::

    You cannot export a recipe as an asset or a :code:`.tif` file without a small computation quota. If you are a new user, see :doc:`../setup/resource`.

In the upper-right corner, select the :btn:`<fa-solid fa-cloud-arrow-down>` button to open the **Retrieve** panel, where you can select the exportation parameters.

.. thumbnail:: ../_images/cookbook/planet_mosaic/retrieve.png
    :title: The **Retrieve** panel of the Planet mosaic (earlier version, without the :guilabel:`kndvi` band and the :guilabel:`Google Drive` destination)
    :group: planet-mosaic-recipe

Bands to retrieve
^^^^^^^^^^^^^^^^^

Select the band(s) to export with the mosaic in **Bands to retrieve**. There is no maximum number of bands, but exporting useless bands will only increase the size and time of the output. For a description of each band and index, see :doc:`../feature/optical_bands`.

.. tip::

    There is no fixed rule to the band selection. Each index is more adapted to a set of analyses in a defined biome. The knowledge of the study area, the evolution expected and the careful selection of an adapted band combination will improve the quality of downstream analysis.

Raw bands
"""""""""

-   :guilabel:`blue`: blue
-   :guilabel:`green`: green
-   :guilabel:`red`: red
-   :guilabel:`nir`: near-infrared

Indexes
"""""""

-   :guilabel:`ndvi`: `Normalized difference vegetation index <https://en.wikipedia.org/wiki/Normalized_difference_vegetation_index>`__
-   :guilabel:`ndwi`: `Normalized difference water index <https://en.wikipedia.org/wiki/Normalized_difference_water_index>`__
-   :guilabel:`evi`: `Enhanced vegetation index <https://doi.org/10.1016/S0034-4257(02)00096-2>`__
-   :guilabel:`evi2`: `Two-band enhanced vegetation index <https://doi.org/10.1016/j.rse.2008.06.006>`__
-   :guilabel:`savi`: `Soil-adjusted vegetation index <https://doi.org/10.1016/0034-4257(88)90106-X>`__
-   :guilabel:`kndvi`: `Kernel normalized difference vegetation index <https://doi.org/10.1126/sciadv.abc7447>`__

The indexes are stored as integers, multiplied by 10,000 (e.g. an NDVI of 0.75 is stored as 7500).

Scale
^^^^^

You can set a custom scale for exportation by selecting a value in metres (m). The default is **3 m**. Note that requesting a smaller resolution than the native resolution of the data will not improve the quality of the output, just its size. Planet basemaps have a resolution of about 4.8 m, and Planet daily imagery about 3 m (see the `Planet imagery product specifications <https://assets.planet.com/docs/Planet_Combined_Imagery_Product_Specs_letter_screen.pdf>`__).

Destination
^^^^^^^^^^^

Choose a single destination for the export:

-   :guilabel:`Google Earth Engine asset`: the image is exported to your GEE account as an asset. You can export it either as a single **Image** or as an **Image collection** (tiled, which is better suited to large exports), and set its sharing to **Private** or **Public**. The **Asset ID** field defines where the asset is saved in your GEE account.
-   :guilabel:`Google Drive`: the image is exported to the Google Drive of the connected Google account.
-   :guilabel:`SEPAL workspace`: the image is written to your SEPAL files in :code:`.tif` format. The **Workspace path** defines the destination folder (by default :code:`downloads/<recipe name>`, or :code:`downloads/<project name>/<recipe name>` if the recipe belongs to a project), and the **Filename prefix** is added to the name of every exported file (by default, the recipe name).

.. note::

    The **Google Earth Engine asset** and **Google Drive** destinations are only displayed when a Google account is connected to SEPAL. If they are missing, please refer to `Connect SEPAL to GEE <../setup/gee.html>`__.

Select :guilabel:`More` to show additional export settings (e.g. **Shard size**, **Tile size**, **CRS** and **CRS transform**). The default values are suitable in most cases; reduce the shard or tile size if the export runs out of memory.

Select :guilabel:`Retrieve` to start the export process.

Exportation status
^^^^^^^^^^^^^^^^^^

Follow the export in the **Tasks** tab (lower-left corner). For more information, see :doc:`../feature/tasks`.

Access
^^^^^^

Once the export to the SEPAL workspace is complete, you can access the data in your SEPAL folders. By default, the data are stored in the :code:`downloads` folder using the following format:

.. code-block::

    .
    └── downloads/
        └── <recipe name>/
            ├── <recipe name>_<gee tile id>.tif
            ├── <recipe name>_<gee tile id>.tif
            ├── ...
            ├── <recipe name>_<gee tile id>.tif
            └── <recipe name>.vrt

.. note::

    Understanding how images are stored in a Planet mosaic is only required if you want to manually use them. The SEPAL applications are bound to this tiling system and can digest the information for you.

The data are stored in a folder named after the recipe (see `Start`_). Large images are too big to be exported as a single file, so they are divided into smaller tiles (:code:`.tif` files), which are brought back together by a :code:`<recipe name>.vrt` file.

.. tip::

    The full folder, with all its files, is required to read the :code:`.vrt` file.

.. important::

    Now that you have exported the Planet mosaic to your SEPAL workspace, it can be downloaded to your computer using `file exchange options <../setup/filezilla.html>`__ or used in other SEPAL workflows.
