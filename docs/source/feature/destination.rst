Export destinations
===================
*Export the output of a recipe to Google Earth Engine, Google Drive or your SEPAL workspace*

Most SEPAL recipes produce an image, which you can export from the **Retrieve** panel (select :btn:`<fa-solid fa-cloud-arrow-down>` in the upper-right corner of the recipe). In each recipe's article, the Retrieve section describes the bands you can export and the default scale. This page describes the destinations and their settings, which are the same for all recipes. Following the export and accessing the exported files are described in the recipe's article.

.. thumbnail:: ../_images/feature/destination/destination.png
    :title: The **Retrieve** panel of an optical mosaic, with the **Retrieve** button (upper-right corner) and the **Destination** field
    :group: destination

Choose a destination
--------------------

In the **Retrieve** panel, choose a single **Destination** for the export:

-   :guilabel:`Google Earth Engine asset`: the image is saved as an asset in your Google Earth Engine (GEE) account.
-   :guilabel:`Google Drive`: the image is saved in the Google Drive of your connected Google account, as :code:`.tif` files.
-   :guilabel:`SEPAL workspace`: the image is saved in your SEPAL workspace, as :code:`.tif` files gathered by a :code:`.vrt` file.

.. note::

    -   The **Google Earth Engine asset** and **Google Drive** destinations are only displayed when a Google account is connected to SEPAL. If they are missing, see :doc:`../setup/gee`.
    -   Not every recipe offers all three destinations (see `Destinations by recipe`_).
    -   Bands with several values per pixel (e.g. CCDC segment bands) can only be saved as a GEE asset.

Google Earth Engine asset
-------------------------

-   **Asset type**:

    -   :guilabel:`Image`: the recipe is exported as a single image asset.
    -   :guilabel:`Image collection`: the recipe is split into tiles, each exported as one image of an image collection. This is better suited to large exports, as it shows the progress of the export and allows you to resume an export that failed or was canceled.

-   **Asset ID**: where the asset is saved in your GEE account (by default, :code:`projects/<cloud project>/assets/<recipe name>`). Select :btn:`<fa-solid fa-folder-open>` to choose another location, or :btn:`<fa-solid fa-copy>` to copy the ID.

    SEPAL checks the **Asset ID** before you can retrieve:

    -   An asset ID can only contain letters, numbers, periods, hyphens, underscores and forward slashes (no spaces).
    -   If an image or image collection already exists with this ID, choose whether to :guilabel:`Replace` it. For an existing **Image collection**, you can also :guilabel:`Resume` it: the images already in the collection are kept and only the missing ones are exported (e.g. to complete an export that failed).
    -   If another type of asset (e.g. a table) already exists with this ID, or if another task is already exporting to it, choose another asset ID.

-   **Sharing**: :guilabel:`Private` (only you can access the asset) or :guilabel:`Public` (anyone can access the asset).

Google Drive
------------

This destination has no settings. The files are saved in the :code:`SEPAL/exports/<recipe name>_<date and time>` folder of your Google Drive. The exact folder name is shown as **Drive folder** in the details of the task (see :doc:`tasks`).

SEPAL workspace
---------------

-   **Workspace path**: the folder of your SEPAL workspace where the files are saved. By default, :code:`downloads/<recipe name>`, or :code:`downloads/<folder>/<recipe name>` if the recipe is stored in a folder of your recipe list. Select :btn:`<fa-solid fa-folder-open>` to browse your workspace, where you can also create a new folder. The folder must not exist yet or be empty, and no other task can be exporting to it.
-   **Filename prefix**: added to the name of every exported file. By default, the recipe name.

.. tip::

    SEPAL remembers where you export the recipes of a folder: after a retrieve, the next recipes of the same folder propose the same asset folder or workspace folder by default.

More settings
-------------

Select :guilabel:`More` to show additional export settings. The default values are suitable in most cases; some recipes use other defaults (see the recipe's article).

.. list-table::
    :header-rows: 1
    :widths: 25 20 55

    * - Setting
      - Default
      - Description
    * - **Shard size**
      - 256 pixels
      - The size of the pieces GEE breaks the image into for processing. If the export runs out of memory, try with a smaller value.
    * - **Tile size**
      - 2 degrees
      - Only for an :guilabel:`Image collection` asset or a :doc:`../cookbook/time_series`. The size of the tiles the image is split into. If the export runs out of memory, try with a smaller value.
    * - **File dimensions multiple**
      - 10 (2 for a :doc:`../cookbook/time_series`)
      - Only for the :guilabel:`SEPAL workspace`. The maximum file size, in multiples of the shard size (e.g. 10 x 256 = 2560 x 2560 pixels; at most 131072). Use a smaller value for smaller files.
    * - **CRS**
      - :code:`EPSG:4326`
      - The coordinate reference system of the exported image.
    * - **CRS transform**
      - None
      - Optionally, the affine transform of the exported image.

Destinations by recipe
----------------------

The destinations offered by each recipe:

.. list-table::
    :header-rows: 1
    :widths: 40 20 20 20

    * - Recipe
      - GEE asset
      - Google Drive
      - SEPAL workspace
    * - :doc:`../cookbook/optical_mosaic`, :doc:`../cookbook/radar_mosaic`, :doc:`../cookbook/planet_mosaic`, :doc:`../cookbook/classification`, :doc:`../cookbook/class_change`, :doc:`../cookbook/band_math`, :doc:`../cookbook/ccdc_slice`, Regression, Unsupervised classification, Stack, Masking, Remapping, Index change, Land surface phenology, LandTrendr, Change alerts, Forest change alerts (PyEO), BAYTS alerts, DIAS, EE asset
      - Yes
      - Yes
      - Yes
    * - :doc:`../cookbook/ccdc`, BAYTS historical layer
      - Yes
      - No
      - No
    * - :doc:`../cookbook/time_series`
      - No
      - No
      - Yes

.. note::

    The **Sampling design** recipe exports a table of sampling points instead of an image; see :doc:`../cookbook/sampling_design`.
