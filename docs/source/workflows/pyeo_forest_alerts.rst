.. _pyeo-forest-alerts:

PyEO Forest Alerts on SEPAL
===========================
*Detect forest loss from Sentinel-2 imagery by combining SEPAL recipes and the alert validation tool in one step-by-step workflow*

.. admonition:: acknowledgements

    The SEPAL team thanks the University of Leicester Institute for Environmental Futures and the AIM4Forests project for contributing this article to SEPAL documentation. The workflow builds on the Pyeo Python package described in Roberts et al. (2022).

.. TODO(authors): confirm the acknowledgement wording and add an author note
   (see the "Author" note in mangrove_mapping.rst) before the pull request.

.. TODO(assets): every asset path in this article is a placeholder. Replace the
   definitions below with the real paths, once, and the whole article updates.
   Search for "ASSET_" to find every use. See the actions report for the full list.

.. |ASSET_BRAZIL_AOI| replace:: ``<ASSET_BRAZIL_AOI>``
.. |ASSET_BRAZIL_TRAINING_POINTS| replace:: ``<ASSET_BRAZIL_TRAINING_POINTS>``
.. |TRAINING_POINTS_CLASS_COLUMN| replace:: ``<TRAINING_POINTS_CLASS_COLUMN>``
.. |ASSET_BRAZIL_BASELINE_MOSAIC| replace:: ``<ASSET_BRAZIL_BASELINE_MOSAIC>``
.. |ASSET_BRAZIL_RECENT_MOSAIC| replace:: ``<ASSET_BRAZIL_RECENT_MOSAIC>``
.. |ASSET_BRAZIL_CHANGE_REPORT| replace:: ``<ASSET_BRAZIL_CHANGE_REPORT>``
.. |ASSET_GHANA_AOI| replace:: ``<ASSET_GHANA_AOI>``
.. |ASSET_GHANA_TRAINING_POINTS| replace:: ``<ASSET_GHANA_TRAINING_POINTS>``
.. |ASSET_KENYA_AOI| replace:: ``<ASSET_KENYA_AOI>``
.. |ASSET_KENYA_TRAINING_POINTS| replace:: ``<ASSET_KENYA_TRAINING_POINTS>``

Overview
--------

Standard change detection gives one "before and after" view of land-cover change. Python for Earth Observation (PyEO) Forest Alerts System (FAS) goes further: it checks whether a change is *consistent* across a monitoring time series, and summarizes the result in a change report. PyEO is an open-source Python library developed by the University of Leicester (Pacheco-Pascagaza et al., 2022; Roberts et al., 2022; Reading et al., 2024).

**PyEO Forest Alerts on SEPAL** is the SEPAL implementation of this method. It is not a single tool: you create alerts by combining several SEPAL recipes, then review them with the alert validation app. This article is a training tutorial that takes you through the whole chain, one screen at a time, using a pilot site in Mato Grosso, Brazil.

In this article, learn how to:

-   register for the accounts and resources you need (:ref:`Section 1 <pyeo-setup>`);
-   choose the tutorial site and its parameters (:ref:`Section 2 <pyeo-site>`);
-   prepare a SEPAL folder for the site's recipes (:ref:`Section 3 <pyeo-preparation>`);
-   build a baseline optical mosaic (:ref:`Section 4 <pyeo-mosaic>`);
-   classify the baseline to create a land cover map and trained classifier (:ref:`Section 5 <pyeo-classification>`);
-   generate and export a change report with the **Forest change alerts (PyEO)** recipe (:ref:`Section 6 <pyeo-alerts>`); and
-   validate the alerts and export the results (:ref:`Section 7 <pyeo-validation>`).

The workflow
~~~~~~~~~~~~

The workflow has five stages. Each stage produces an output that the next stage uses.

.. graphviz::

    digraph pyeo {
        rankdir=LR;
        node [shape=box, style="rounded,filled", fontname="Helvetica", fontsize=11, color="#61716B", fontcolor="#24322E"];
        edge [fontname="Helvetica", fontsize=9, color="#61716B", fontcolor="#61716B"];
        prep [label="1. Preparation\nAccounts, folder,\nrecipes", fillcolor="#F3D878"];
        mosaic [label="2. Mosaic\nBaseline optical\nmosaic", fillcolor="#F2B857"];
        classif [label="3. Classification\nBaseline land cover\nmap and classifier", fillcolor="#E99B72"];
        alerts [label="4. PyEO Alerts\nChange report", fillcolor="#DF6F7B"];
        valid [label="5. Validation\nConfirmed alerts", fillcolor="#CC66A5"];
        prep -> mosaic [label="AOI"];
        mosaic -> classif [label="baseline\nmosaic"];
        classif -> alerts [label="classification\nrecipe"];
        alerts -> valid [label="change report\nasset"];
    }

.. list-table::
    :header-rows: 1
    :widths: 20 30 50

    * - Stage
      - SEPAL tool
      - What you produce
    * - 1. Preparation
      - **Process** tab, folders and recipes
      - A folder that holds the recipes of one site
    * - 2. Mosaic
      - **Optical mosaic** recipe
      - A cloud-free baseline mosaic, exported as a Google Earth Engine (GEE) asset
    * - 3. Classification
      - **Classification** recipe
      - A land-cover map of the baseline and a trained classifier
    * - 4. PyEO Alerts
      - **Forest change alerts (PyEO)** recipe
      - A change report, exported as a GEE asset
    * - 5. Validation
      - **Deforestation alert analysis** app
      - Reviewed alerts, reports and GIS files

.. note::

    The workflow runs for one area of interest (AOI). To monitor other areas, or to compare how parameters change the result for the same area, duplicate your recipes and adapt them.

.. tip::

    The tutorial site covers about 30 km². Sites of this size run comfortably within the GEE computation limits of a free account. Longer monitoring windows or larger areas use more GEE quota, and may time out.

.. _pyeo-setup:

1. Registration and setup
-------------------------

Before starting, create accounts on two platforms and request the resources you need to export data.

1.1 Google Earth Engine
~~~~~~~~~~~~~~~~~~~~~~~

SEPAL's processing recipes run on GEE, so a GEE account is required. A Google account is required to sign up for GEE.

1. Go to `earthengine.google.com <https://earthengine.google.com>`__.
2. Sign up using a Google account.
3. Register a project for noncommercial use, or for commercial use if that applies to you, and wait for approval (usually from a few hours to a few days).

.. thumbnail:: ../_images/setup/register/gee_landing.png
    :title: Request access to GEE
    :width: 60%

.. seealso::

    For a step-by-step walkthrough, including how to create a Google Cloud project and set up your **Home** folder, see :doc:`../setup/gee`.

1.2 SEPAL
~~~~~~~~~

1. Go to `sepal.io <https://sepal.io>`__ and register for a free account.
2. Complete email verification and create a password.

.. seealso::

    For a step-by-step walkthrough of SEPAL registration, see :doc:`../setup/register`.

1.3 Connect SEPAL to GEE
~~~~~~~~~~~~~~~~~~~~~~~~

Connect your GEE account in SEPAL so that recipes can read from and write to your GEE assets.

.. important::

    You cannot export the change report, or any other recipe, to GEE if your SEPAL and GEE accounts are not connected. See :doc:`../setup/gee` for the connection steps.

1.4 Request SEPAL resources
~~~~~~~~~~~~~~~~~~~~~~~~~~~

SEPAL is free to use, but new accounts start with no spending or storage allowance. This workflow needs resources for two reasons:

-   exporting data to GEE (the baseline mosaic and the change report) requires a small computation quota; and
-   the **Deforestation alert analysis** app runs on a SEPAL instance, so it requires instance spending. It also stores the data that it downloads, which requires storage spending.

Request the allowance before you start, so that you can complete every stage.

1. Select the **User report** button (displayed as **$ 0/h**) in the lower-right corner of the **SEPAL interface**.
2. Select **Request additional resources**.
3. Request USD 20/month of instance spending and USD 20/month of storage spending. This is sufficient for the tutorial.
4. Enter a short message describing your work (for example, "Forest alerts tutorial") and select **Apply**.

.. TODO(screenshot): the request form now has to be captured with the instance and storage
   spending fields filled in. Confirm whether USD 20/month is entered once for each field
   (this text) or as one combined amount, and whether a storage quota in GB is also needed.

.. thumbnail:: ../_images/setup/register/sepal_request_button.png
    :title: The user report button
    :width: 49%
    :group: pyeo-resources

.. thumbnail:: ../_images/setup/register/sepal_request_form.png
    :title: The resource request form
    :width: 49%
    :group: pyeo-resources

.. important::

    You cannot export a recipe as an asset or a :code:`.tif` file without a small computation quota, and you cannot run the **Deforestation alert analysis** app (:ref:`Section 7 <pyeo-validation>`) without instance spending. See :doc:`../setup/resource` for more information.

.. tip::

    When you start the **Deforestation alert analysis** app in :ref:`Section 7 <pyeo-validation>`, select a **c4** instance. It is sufficient for the tutorial and keeps your spending low. Close the instance when you have finished.

.. _pyeo-site:

2. Tutorial site and parameters
-------------------------------

This tutorial follows the Brazil pilot site. The table lists every parameter that you will set. Keep it open as you work: each parameter is entered at the stage shown in the last column.

.. _pyeo-brazil-table:

.. list-table:: Brazil pilot site: position and parameters
    :header-rows: 1
    :widths: 28 52 20

    * - Parameter
      - Value
      - Used in
    * - Area of interest (AOI)
      - Brazil, Mato Grosso State. Centre: 15.02° S, 59.16° W. Extent: about 5.4 × 5.6 km (≈ 30 km²)
      - Sections :ref:`4 <pyeo-mosaic>` and :ref:`6 <pyeo-alerts>`
    * - AOI asset path
      - |ASSET_BRAZIL_AOI|
      - Sections :ref:`4 <pyeo-mosaic>` and :ref:`6 <pyeo-alerts>`
    * - Training points asset path
      - |ASSET_BRAZIL_TRAINING_POINTS|
      - Section :ref:`5 <pyeo-classification>`
    * - Data source
      - Sentinel-2 (S2)
      - Sections :ref:`4 <pyeo-mosaic>` and :ref:`6 <pyeo-alerts>`
    * - Baseline period
      - 2019-01-01 to 2020-01-01 (target date: 2019-07-02)
      - Section :ref:`4 <pyeo-mosaic>`
    * - Monitoring period
      - 2021-05-01 to 2021-08-31
      - Section :ref:`6 <pyeo-alerts>`
    * - Land-cover classes
      - Forest (1), Soil (2), Grassland (3) and Dry_Forest (4)
      - Section :ref:`5 <pyeo-classification>`
    * - Class transitions
      - FROM {Forest} → TO {Soil, Grassland}
      - Section :ref:`6 <pyeo-alerts>`
    * - Wavebands
      - Blue, Green, Red, NIR, SWIR1, SWIR2, Red-Edge1, Red-Edge2, Red-Edge3, Red-Edge4, Aerosol, Water Vapor
      - Section :ref:`4 <pyeo-mosaic>`
    * - Imagery corrections
      - Surface reflectance (SR) only; orbit overlap: keep; tile overlap: quick remove
      - Sections :ref:`4 <pyeo-mosaic>` and :ref:`6 <pyeo-alerts>`
    * - Maximum scene cloud cover
      - 25%
      - Sections :ref:`4 <pyeo-mosaic>` and :ref:`6 <pyeo-alerts>`
    * - Cloud masking
      - SEPAL cloud score: maximum cloud probability 30%. Sentinel-2 Cloud Score+ (band cs_cdf): maximum cloud probability 45%
      - Sections :ref:`4 <pyeo-mosaic>` and :ref:`6 <pyeo-alerts>`
    * - Detection rules
      - Require drop: yes (NDVI). Minimum drop: 0.36. Minimum repeatability: 75%. Minimum cumulative detections: 5 images. Minimum from detections: 2 images. Minimum to detections: 2 images
      - Section :ref:`6 <pyeo-alerts>`

.. TODO(parameters): the values above follow the screen captures, except the maximum
   scene cloud cover (the captures show 24%). The previously published Brazil table used
   75% scene cloud cover, 30% per-pixel cloud probability, a 2020 monitoring period and
   FROM {Forest, Dry Forest}. Resolve before publishing. See the actions report.

.. note::

    The AOI covers a small part of Mato Grosso. To work with your own area, replace the AOI and training points and adjust the dates and classes to your landscape. The workflow is the same.

Other pilot sites
~~~~~~~~~~~~~~~~~

You can also follow this tutorial with the Ghana or Kenya pilot sites. Use the Brazil table above as a template, and replace the values with those below.

.. list-table::
    :header-rows: 1
    :widths: 20 40 40

    * - Parameter
      - Ghana, Ashanti Region
      - Kenya, Trans Nzoia County
    * - AOI asset path
      - |ASSET_GHANA_AOI|
      - |ASSET_KENYA_AOI|
    * - Training points asset path
      - |ASSET_GHANA_TRAINING_POINTS|
      - |ASSET_KENYA_TRAINING_POINTS|
    * - Baseline period
      - 2022-01-01 to 2023-01-01
      - 2020-01-01 to 2021-01-01
    * - Monitoring period
      - 2023-01-01 to 2024-01-01
      - 2021-01-01 to 2022-01-01
    * - Land-cover classes
      - Forest, Soil and Disturbed Vegetation
      - Forest, Soil, Grassland and Urban
    * - Class transitions
      - FROM {Forest} → TO {Soil, Disturbed Vegetation}
      - FROM {Forest} → TO {Soil, Grassland, Urban}
    * - Maximum scene cloud cover
      - 75%
      - 75%
    * - Per-pixel maximum cloud probability
      - 20%
      - 30%

.. _pyeo-preparation:

3. Stage 1 – Preparation
------------------------

*Stage 1 of 5: organize your work in a SEPAL folder.*

Every step in this workflow is saved as a SEPAL *recipe*, a record of the parameters used to make a dataset. Recipes that belong together are kept in a *folder*, so the whole chain for one site stays in one place.

3.1 Open the Process tab and select a folder
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. Open the **Process** tab in the **SEPAL interface**.
2. Under the **Add recipe** button drop-down menu, select **Add folder** and create a new folder called **Brazil_MatoGrosso**.
3. Open the folder **Brazil_MatoGrosso**.

.. TODO(UI): SEPAL now uses folders, not projects, to organize recipes. Confirm the exact
   steps and labels for creating and opening a folder, and update this section.

.. TODO(screenshot): recapture select_project.png, project_recipes.png and add_recipe.png
   for the folder interface (and rename the first two, for example select_folder.png).

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/select_project.png
    :title: Select the folder for the pilot site
    :group: pyeo-preparation

The recipe list now shows only the recipes of the selected folder. As you work through this article, the list grows to hold the whole chain.

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/project_recipes.png
    :title: The recipes of the Brazil folder, listed together
    :group: pyeo-preparation

3.2 Plan your recipes
~~~~~~~~~~~~~~~~~~~~~

You will create three recipes, one per stage. Name them by site and year, so that each one is easy to find again.

.. list-table::
    :header-rows: 1
    :widths: 20 30 50

    * - Stage
      - Recipe type
      - Example name
    * - 2. Mosaic
      - **Optical mosaic**
      - :code:`Optical_mosaic_Brazil_MatoGrosso_2019`
    * - 3. Classification
      - **Classification**
      - :code:`Classification_Brazil_MatoGrosso_2019`
    * - 4. PyEO Alerts
      - **Forest change alerts (PyEO)**
      - :code:`Forest_alerts_BrazilMatoGrosso_2019_2021_S2`

.. note::

    The SEPAL team recommends the naming convention :code:`Forest_alerts_<aoi_name>_<baseline_year>_<monitoring_year>_<sensor>` for forest alert recipes.

3.3 Add a recipe
~~~~~~~~~~~~~~~~

To create a recipe, select **Add recipe**. The **Create recipe** window lists the available recipe types. Use the filters (**All**, **Mosaic**, **Time series**, **Change** and **Alerts**) to find the one you need.

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/add_recipe.png
    :title: The Create recipe window
    :group: pyeo-preparation

SEPAL opens each new recipe in its own tab. To rename a recipe, double-click its tab and enter the new name.

.. _pyeo-mosaic:

4. Stage 2 – Mosaic
-------------------

*Stage 2 of 5: build the baseline image.*

PyEO compares new images against a baseline, so the first recipe builds a cloud-free optical mosaic that represents the land cover before the monitoring period. This mosaic is the baseline that you classify in the next stage.

.. note::

    **Why Sentinel-2?** Its 10 m resolution reveals small features, such as dirt access roads, and its 5-day revisit time gives more observations than Landsat for short monitoring periods. Only Landsat can monitor deforestation before 2017. This recipe does not accept radar imagery.

4.1 Create the recipe and select the AOI
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. Select **Add recipe** > **Optical mosaic**.
2. Rename the recipe :code:`Optical_mosaic_Brazil_MatoGrosso_2019`.
3. Select the **AOI** tab.
4. Select **EE table** as the AOI selection method.
5. Enter the asset path |ASSET_BRAZIL_AOI|. Under **Rows**, select **Include all**.
6. Select **Next**.

The AOI appears on the map.

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/mosaic_aoi.png
    :title: Select the AOI from an Earth Engine table
    :group: pyeo-mosaic

.. tip::

    Use the same AOI in every recipe of the workflow so that the mosaic, classification and change report line up.

4.2 Set the baseline dates
~~~~~~~~~~~~~~~~~~~~~~~~~~

A one-year window covers a full cycle of vegetation growth and captures the seasonal variation of the land cover. Use a baseline that represents a stable period.

1. Select the **DAT** tab.
2. Select **More** and set the **Target date** to :code:`2019-07-02`.
3. Set **Past seasons** and **Future seasons** to 0.

The window now runs from 2019-01-01 to 2020-01-01, so only imagery from the baseline year is used.

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/mosaic_dates.png
    :title: A one-year baseline window around the target date
    :group: pyeo-mosaic

4.3 Select the imagery source
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. Select the **SRC** tab.
2. Under **Data sets**, select **S2**.
3. Set **Max cloud cover %** to 25.

Scenes with more cloud cover than this are left out of the mosaic. A relatively high value lets SEPAL consider more images; the pixel-level cloud masking in the next step removes the cloudy pixels.

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/mosaic_sources.png
    :title: Select Sentinel-2 and the maximum scene cloud cover
    :group: pyeo-mosaic

4.4 Set corrections and cloud masking
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. Select the **CMP** tab and activate **More** options.
2. Under **Corrections**, select **SR** (surface reflectance).
3. Under **Orbit overlap**, select **Keep**. Under **Tile overlap**, select **Quick remove**.
4. Under **Cloud masking**, set the **SEPAL cloud score** to a maximum cloud probability of 30%.
5. Add **S2 Cloud Score+**, select the **CS_CDF** band and set the maximum cloud probability to 45%.
6. Leave the other parameters at their default values.

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/mosaic_composite.png
    :title: Corrections and cloud masking for the baseline mosaic
    :group: pyeo-mosaic

.. tip::

    Per-pixel cloud masking matters most in the monitoring stage, because cloud and haze can look like forest loss. You will use the same masking values there (:ref:`Section 6.5 <pyeo-alerts-preprocess>`).

4.5 Export the baseline mosaic
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Export the mosaic as a GEE asset. The asset loads much faster than the recipe, which speeds up the classification stage. This tutorial follows the parameters showed in the table in :ref:`Section 2 <pyeo-site>` for exporting the baseline mosaic. 

1. Select the **Retrieve** button (cloud icon) in the upper-right corner of the map.
2. Select the bands to **Retrieve**. The tutorial uses the following wavebands: Blue, Green, Red, NIR, SWIR1, SWIR2, Red-Edge1, Red-Edge2, Red-Edge3, Red-Edge4, Aerosol, Water Vapor.
3. Set **Scale** to 10 meters. 
4. Select **Google Earth Engine asset** as the destination.
5. Enter the asset type as **Image** and ID |ASSET_BRAZIL_BASELINE_MOSAIC|.
6. Select **Retrieve**.

.. TODO(screenshot): capture the Retrieve window of the optical mosaic recipe.
.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/mosaic_export.png
    :title: Baseline mosaic exported as a GEE asset
    :group: pyeo-mosaic

The export runs as a task. When it finishes, the asset appears in your GEE **Assets** list.

.. seealso::

    See :doc:`../cookbook/optical_mosaic` for a full description of the **Optical mosaic** recipe.

.. _pyeo-classification:

5. Stage 3 – Classification
---------------------------

*Stage 3 of 5: classify the baseline.*

PyEO identifies change by classifying every monitoring image and comparing the result with the classified baseline. The **Classification** recipe creates both the baseline land-cover map and the classifier that PyEO applies later to the monitoring time series.

5.1 Select the image to classify
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. Select **Add recipe** > **Classification**.
2. Rename the recipe :code:`Classification_Brazil_MatoGrosso_2019`.
3. In the **IMG** tab, select **Add** > **Earth Engine asset**.
4. Enter the asset ID of the baseline mosaic: |ASSET_BRAZIL_BASELINE_MOSAIC|.

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/class_images.png
    :title: The baseline mosaic is the image to classify
    :group: pyeo-classification

.. tip::

    If you did not export the baseline mosaic, you can select the **Optical mosaic** recipe instead of the asset. The classification then takes longer to load.

5.2 Define the legend
~~~~~~~~~~~~~~~~~~~~~

The legend lists the land-cover classes. In the **LEG** tab, add the four classes of the pilot site. Each class has a numeric value and a colour.

.. list-table::
    :header-rows: 1
    :widths: 20 40 40

    * - Value
      - Class
      - Colour
    * - 0
      - Forest
      - Dark green
    * - 1
      - Soil
      - Orange
    * - 2
      - Grassland
      - Light green
    * - 3
      - Dry_Forest
      - Tan

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/class_legend.png
    :title: The four land-cover classes of the Brazil pilot site
    :group: pyeo-classification

5.3 Add the training data
~~~~~~~~~~~~~~~~~~~~~~~~~

Training points tell the classifier what each class looks like. SEPAL uses points, not polygons, so the placement and accuracy of the points directly determine the quality of the classification.

1. Select the **TRN** tab.
2. Select **Add** > **Earth Engine table**.
3. Enter the asset ID |ASSET_BRAZIL_TRAINING_POINTS|.
4. Select |TRAINING_POINTS_CLASS_COLUMN| as the column that holds the class value.
5. Select **Add**.

The points are clustered on the map and coloured by class.

.. TODO(parameters): confirm the class column name and whether the points are added as an
   Earth Engine table (this text) or a CSV file (as in the screen captures).

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/class_training_data.png
    :title: Training points are added from an external source
    :group: pyeo-classification

.. important::

    Check your training points carefully. A misplaced point teaches the classifier the wrong class and can create false alerts later. You will verify classifier performance in Stage 4, using the from-class and to-class count layers of the change report.

5.4 Configure the classifier
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. Select the **CLS** tab.
2. Select **Random forest** as the classifier **Type**.
3. Set the **Number of trees** to 25.
4. Leave the other parameters at their default values and select **Apply**.

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/class_classifier.png
    :title: Random forest classifier with 25 trees
    :group: pyeo-classification

5.5 Review the classification
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The map shows four linked panes: the mosaic with the training points, the classification, and the class-probability layers. Point at a pixel to read its class and a confidence value. Use the panes to check that the baseline classification looks plausible: forest should be green, and cleared fields should be soil or grassland.

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/class_result.png
    :title: The classified baseline beside the mosaic and class probability
    :group: pyeo-classification

If an area is wrong, select a training point on the map to see its coordinates and class. Select a different class to re-label the point, or select **Remove** to delete it. The classification updates after your changes.

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/class_check_point.png
    :title: Check, correct or remove a training point
    :group: pyeo-classification

.. important::
  
    The classification is the baseline for the change report. Check it carefully, because errors here create false alerts later. Make sure to understand how the algorithm works and how to adjust its parameters. 
.. seealso::

    See :doc:`../cookbook/classification` for a full description of the **Classification** recipe.

.. _pyeo-alerts:

6. Stage 4 – PyEO Alerts
------------------------

*Stage 4 of 5: generate the change report.*

The **Forest change alerts (PyEO)** recipe applies the trained classifier to every image in the monitoring period and compares each result with the classified baseline. It reports where, and when, land cover changed from one of the classes you selected to another, and how consistent that change is.

6.1 Create the recipe
~~~~~~~~~~~~~~~~~~~~~

1. Select **Add recipe** > **Forest change alerts (PyEO)**.
2. Rename the recipe :code:`Forest_alerts_BrazilMatoGrosso_2019_2021_S2`.

The recipe has five tabs in the lower-right corner. Work through them in order.

.. list-table::
    :header-rows: 1
    :widths: 20 80

    * - Tab
      - What it sets
    * - **AOI**
      - The area of interest
    * - **SRC**
      - The classification recipe, optical datasets, maximum scene cloud cover and from/to classes
    * - **DAT**
      - The dates of the baseline and monitoring windows
    * - **PRC**
      - Pre-processing parameters
    * - **OPT**
      - The detection rules that confirm a change

6.2 Select the AOI
~~~~~~~~~~~~~~~~~~

1. Select the **AOI** tab.
2. Select **EE table** and enter |ASSET_BRAZIL_AOI|.
3. Under **Rows**, select **Include all**, then select **Next**.

.. TODO(screenshot): capture the AOI tab of the Forest change alerts (PyEO) recipe.

6.3 Select the classification and the from/to classes
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The **SRC** tab links the recipe to the baseline classification and defines which changes to monitor.

1. Select the **SRC** tab.
2. Under **Classification recipe**, select :code:`Classification_Brazil_MatoGrosso_2019`.
3. Check **Optical datasets**. SEPAL selects the sources that were used to create the baseline (**S2**). The same sources are used for the monitoring time series.
4. Set the **Maximum scene cloud cover** for each monitoring image. The value is inherited from the mosaic used by the classification, and you can change it. Keep it relatively high to allow more images for evaluation. Images above this value are removed from the time series.
5. Under **From classes (baseline)**, select **Forest**.
6. Under **To classes (monitoring)**, select **Soil** and **Grassland**.
7. Select **Next**.

These classes come from the classification recipe, so changing the classes there changes the choices here.

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/alerts_sources.png
    :title: Link the classification and select the from and to classes
    :group: pyeo-alerts

6.4 Set the monitoring dates
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The **DAT** tab shows the **Baseline window**, which is inherited from the classification recipe and cannot be changed here. Set the **Monitoring window**.

1. Select the **DAT** tab.
2. Set the monitoring window **From** :code:`2021-05-01` **To** :code:`2021-08-31`.
3. Select **Next**.

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/alerts_dates.png
    :title: Baseline window inherited, monitoring window set
    :group: pyeo-alerts

Choose a monitoring window that:

-   starts immediately after the baseline, where possible, to keep the land cover continuous;
-   is long enough for changes to persist beyond the minimum detection thresholds set in the detection rules; and
-   suits the satellite's revisit time (Sentinel-2: 5 days; Landsat 8 and 9: 8 days).

.. TODO(parameters): the tutorial window (2021-05-01 to 2021-08-31) does not start
   immediately after the baseline (ends 2020-01-01). Resolve before publishing.

.. tip::

    The change report starts to compute as soon as the monitoring window is set. You can already explore it, but set the pre-processing parameters and detection rules first, because they change the result.

.. _pyeo-alerts-preprocess:

6.5 Set the pre-processing options
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Pre-processing improves the quality of the images in the monitoring time series. Several options are inherited from the optical mosaic in the classification recipe.

1. Select the **PRC** tab and select show **More**.
2. Under **Corrections**, select **SR**. Select **BRDF** only if you need to correct for bidirectional reflectance distribution function effects, which uses more computation memory.
3. Under **Orbit overlap**, select **Keep**. Under **Tile overlap**, select **Quick remove**.
4. Under **Cloud masking**, set the **SEPAL cloud score** to a maximum cloud probability of 30% and **S2 Cloud Score+** (band **CS_CDF**) to 45%.
5. Select **Close**.

Pixels with a cloud probability above these values are masked out of the monitoring time series. This reduces the chance that cloud or haze is misclassified and reported as a false change.

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/alerts_preprocess.png
    :title: Pre-processing options for the monitoring time series
    :group: pyeo-alerts

.. attention::

    Thin haze that is not removed by cloud masking can still cause misclassification, for example forest classified as grassland. If an alert looks suspicious in the validation stage, check the images behind it for haze.

6.6 Set the detection rules
~~~~~~~~~~~~~~~~~~~~~~~~~~~

The detection rules decide which changes are confirmed as alerts. The values are optional because defaults are provided, but adjust them to suit your goal.

1. Select the **OPT** tab and select show **More**.
2. Set **Require drop** to **Yes** and select **NDVI** as the **Index**.
3. Set the **Minimum drop** to 0.36.
4. Set the **Minimum repeatability** to 75%.
5. Set the **Minimum cumulative detections** to 5 images, and both the **Minimum from detections** and **Minimum to detections** to 2 images.
6. Select **Apply**.

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/alerts_rules.png
    :title: Detection rules
    :group: pyeo-alerts

.. list-table::
    :header-rows: 1
    :widths: 30 70

    * - Parameter
      - Description
    * - **Require drop**
      - **Yes** requires the index to fall by at least the minimum drop between the baseline and a monitoring image before a change is confirmed. **No** does not require an index decrease.
    * - **Index**
      - The spectral index to monitor. Choose from the available indices, such as the normalized difference vegetation index (NDVI), the normalized difference moisture index (NDMI) and the normalized burn ratio (NBR).
    * - **Minimum drop**
      - The smallest decrease of the index, from the baseline to a monitoring image, that counts as change.
    * - **Minimum repeatability**
      - The minimum share of observations after the first change date in which the change is still present. Higher values mean the change has to persist.
    * - **Minimum cumulative detections**
      - The minimum number of images in which a change must be detected.
    * - **Minimum from detections** and **Minimum to detections**
      - The minimum number of images in which a pixel must be classified in the from class and the to class, respectively.

.. TODO(parameters): the descriptions of Minimum repeatability, Minimum cumulative
   detections and Minimum from/to detections must be confirmed with the PyEO
   developers, and the defaults added. The previous recipe page described only
   Require drop, Index, Minimum drop (0.2) and Minimum consecutive detections (2 images).

.. tip::

    PyEO assesses how consistent a change is. For longer-term monitoring, increase the number of detections so that changes must persist longer to be confirmed. For short-term monitoring, such as over one month, lower values report a change sooner but are more likely to include noise. To compare settings quickly, duplicate the recipe and change the parameters in the copy.

6.7 Explore the change report
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

When the change report is ready, the map shows its default layer, **Total changes**: the number of changes between the "from" and "to" classes at each pixel.

The change report has more layers, including the **first change date (FCD) decision map**, which shows the date of the first change that passed the detection rules. To compare layers side by side, arrange them in a four-pane map: the baseline classification, the baseline or recent imagery, the total changes and the first change date.

1. Select the **Layers** button (layers icon) in the upper-right corner of the map.
2. Select **Add** to add a layer, then select **Asset** or **Recipe**, depending on whether you exported the layer as an asset. Add the baseline classification.
3. To add imagery from the end of the monitoring period, first create another **Optical mosaic** recipe for a short, recent window (for example, the last month of the monitoring window), leave the other parameters at their default values and export it. Add it as an asset: |ASSET_BRAZIL_RECENT_MOSAIC|.
4. Drag each layer to a position (centre, a side or a corner) to choose where it appears. Drag it between positions to rearrange it, or off the areas to remove it.
5. Add the change report recipe itself (**This recipe**) and select **Total changes** and **FCD decision map** (the first change date) as the bands to show in two of the panes.

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/alerts_layers.png
    :title: Arrange layers in a grid
    :group: pyeo-alerts-explore

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/alerts_add_layer.png
    :title: Add a layer from an asset or a recipe
    :group: pyeo-alerts-explore

Point at a pixel to read the number of changes and the first change date at that location. Move the pointer to compare locations and see where change is most persistent.

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/alerts_results.png
    :title: Total changes and first change date at a selected pixel
    :group: pyeo-alerts-explore

6.8 Export the change report
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

You need the change report as a GEE asset before you can validate the alerts.

1. Select the **Retrieve** button (cloud icon) in the upper-right corner of the map.
2. Under **Bands to retrieve**, select the bands listed below.
3. Set the **Scale** to 10 meters, to match Sentinel-2.
4. Select **Google Earth Engine asset** as the **Destination** and **Image** as the **Asset type**.
5. Enter the asset ID |ASSET_BRAZIL_CHANGE_REPORT|.
6. Set **Sharing** to **Private**, and select **Retrieve**.

.. list-table::
    :header-rows: 1
    :widths: 40 60

    * - Band
      - Needed for validation
    * - Available image count
      - Recommended
    * - Occluded image count
      - Recommended
    * - Total changes
      - Recommended
    * - Post-FCD change repeatability (%)
      - Recommended
    * - Binary time-series decision
      - **Required** (alert band)
    * - FCD decision map
      - **Required** (date band)
    * - From-class count
      - Recommended
    * - To-class count
      - Recommended

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/alerts_retrieve_bands.png
    :title: Select the bands to retrieve
    :width: 49%
    :group: pyeo-alerts-export

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/alerts_retrieve_asset.png
    :title: Export to a GEE asset
    :width: 49%
    :group: pyeo-alerts-export

.. note::

    You can also export the change report to your SEPAL workspace as a :code:`.tif` file, which you can then download to your computer. See :doc:`../setup/filezilla` for more information about exchanging files with SEPAL. The validation app reads the GEE asset.

The export runs as a task and may take several minutes. When it finishes, the asset appears in your GEE **Assets** list.

.. _pyeo-validation:

7. Stage 5 – Validation
-----------------------

*Stage 5 of 5: confirm which alerts are real.*

A change report shows where PyEO detected a change, not whether the change is forest loss. In the last stage, use the **Deforestation alert analysis** app to review every alert, to record a verdict and to export the results. The app shows before and after Sentinel-2 imagery for each alert, so you can judge it by visual interpretation. 

.. note::

    This section is a guided tour of the app with the PyEO change report. For a complete description of every step and tool, see :doc:`../modules/dwn/alert_module`.

7.1 Open the app and create a project
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. Open the **Apps** tab and start **Deforestation alert analysis**.
2. When SEPAL asks for an instance, select **c4**. It is sufficient for the tutorial. Check that you have requested instance spending (:ref:`Section 1.4 <pyeo-setup>`).
3. In the **Project** window, select **New project**. The window also lets you manage and import saved projects.
4. Enter a name (for example, :code:`Brazil_MatoGrosso_4mnths`) and select **Create**.

A project stores the AOI, alert sources, periods and review results. The **Workflow** panel on the right then opens, with eight steps.

.. TODO(screenshot): confirm the name and location of the app in the Apps tab, and capture
   the instance selection (c4).

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/val_create_project.png
    :title: Create a new project
    :group: pyeo-validation

7.2 Step 1 – Select the AOI
~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. Under **AOI selection method**, select **GEE asset name**.
2. Enter the AOI asset path |ASSET_BRAZIL_AOI|. Set **Column** to **All features**.
3. Select **Select AOI**, then **Next**.

The map zooms to the AOI.

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/val_aoi.png
    :title: Select the area to monitor
    :group: pyeo-validation

7.3 Step 2 - Review period
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

In step 2, define the period of alerts to review.

1. Select **New period**.
2. Set **Start** to :code:`2021-05-01` and **End** to :code:`2021-08-31`.
3. Leave the **Look-back (days)** at 0, so alerts that an earlier period already reported are not searched for. With no earlier period, every alert in the window is kept.
4. Select **Add period**.

The new period is listed with its search window.

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/val_period.png
    :title: Define a review period
    :group: pyeo-validation

7.4 Step 3 – Add the PyEO alerts as a source
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. Select **Add source**.
2. Set **Source type** to **Custom** and enter a **Name** (up to 24 characters), such as :code:`Forest_alerts_Brazil_4m`.
3. Set **Source** to **Earth Engine** and select the exported change report asset, |ASSET_BRAZIL_CHANGE_REPORT|.
4. Set **Alert format** to **SEPAL PyEO alerts**.
5. Set **Alert band** to :code:`binary_timeseries_decision` and **Date band** to :code:`fcd_decision_map`.
6. Select **Add source**.

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/val_add_source.png
    :title: Add the exported change report as an alert source
    :width: 49%
    :group: pyeo-validation

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/val_alert_bands.png
    :title: Map the alert band and the date band
    :width: 49%
    :group: pyeo-validation

The alerts are previewed on the map. Orange marks confirmed (high-confidence) alerts and purple marks probable (low-confidence) alerts.

.. TODO(module): the format hint shown in the Add an alert source window still reads
   "total_changes ... first_change_date_above_threshold". Check the hint text with the
   module developers; this article follows the bands shown in the screen captures.

7.5 Step 4 – Download and harmonize
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The app downloads each alert source for the period and aligns it on a common grid, the *project grid*, so that sources can be compared.

1. Check the **Project grid**. In this tutorial it is :code:`EPSG:32721` at a resolution of 10 m. Select **Save grid** if you change it.
2. Optionally, select **Add mask** to keep alerts inside, or exclude alerts outside, an area. This tutorial does not use a mask.
3. Under **Sources for this period**, select **Download** next to the source.

When the transfer finishes, the source status changes to **Ready**. Select the information icon next to the source to open its details, which report the number of alert pixels found and the range of alert dates.

.. TODO(screenshot): the available capture of the source details panel shows a personal
   asset path. Recapture it with the public path, and check whether a further button
   is needed after the download to complete step 5.

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/val_harmonize.png
    :title: Download and harmonize the alert source
    :group: pyeo-validation

7.6 Step 5 – Integrate & vectorize
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The app combines the downloaded sources, skips pixels that an earlier period already reported, and groups neighbouring alert pixels into clusters. Each cluster becomes an alert polygon that you can review.

1. Under **Sources to combine**, check that your alert source is listed as ready, with its number of alert pixels.
2. Leave **Include probable (unconfirmed) alerts** on to review both confirmed (orange) and probable (purple) alerts.
3. Set the **Minimum cluster size** to 0.5 ha. Clusters smaller than this are dropped.
4. Leave **Keep smaller clusters that touch earlier confirmed loss** selected, and set **Order** to **Bigger clusters first**.
5. Select **Integrate & vectorize** at the bottom of the panel.

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/val_integrate.png
    :title: Group alert pixels into alert polygons
    :group: pyeo-validation

7.6 Step 6 – Additional layers
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

In step 6, you can add extra imagery or reference layers to help the review. This step is optional and is not used in this tutorial.

7.7 Step 7 – Prepare a questionnaire
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Questions capture extra detail about every alert, for example its cause. To add a question:

1. Select **Add question**.
2. Enter the **Question** (for example, :code:`What is the response urgency?`).
3. Choose **One answer** or **Several answers**, and enter the answer **Options** (for example, Month, Week and Today). Select **Add option** for more options.
4. Optionally, allow typed answers or make the question required.
5. Under **Ask when the verdict is**, select the verdicts for which the question is asked (**True alert**, **False positive** or **Needs review**).
6. Save the question.

In this tutorial, the questionnaire has two questions: the loss driver and the response urgency. The default report template is used for the Word reports.

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/val_questionnaire.png
    :title: Add a question to the questionnaire
    :group: pyeo-validation

7.8 Step 8 – Review the alerts
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. Select a review mode: **Solo** for one evaluator, or **Multiple evaluators**.
2. Select **Start analysis**.

For each alert, the app shows a before image and an after image with the alert polygon outlined, and the dates of detection. Compare the two images and select a verdict: **True alert**, **False positive** or **Needs review**. Then answer the questions and select **Save**.

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/val_review_alert.png
    :title: Compare the before and after images of an alert
    :group: pyeo-validation-review

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/val_verdict.png
    :title: Record the verdict and the answers
    :group: pyeo-validation-review

.. tip::

    If an alert looks like forest loss in the change report but not on the images, check the images for haze or cloud (see the **Attention** note in :ref:`Section 6.5 <pyeo-alerts-preprocess>`) and consider tightening the cloud masking.

7.9 Export the results
~~~~~~~~~~~~~~~~~~~~~~

The app exports each reviewed alert in three formats:

-   **Alert data**: a GeoPackage and before/after GeoTIFF images;
-   **Alert report**: a Word document made from the project template; and
-   **Timelapse**: an animated GIF image of the change over time.

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/val_export_products.png
    :title: Export an alert as data, report or timelapse
    :group: pyeo-validation-export

.. figure:: ../_images/workflows/pyeo_forest_alerts/val_timelapse_alert1.gif
    :alt: An animated timelapse of Sentinel-2 images over the first alert, starting 29 May 2021
    :width: 40%

    Example timelapse of the first alert.

The **Overview** shows summary statistics for the reviewed alerts, such as the area detected in total and the area of confirmed loss.

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/val_overview.png
    :title: Summary statistics of the reviewed alerts
    :group: pyeo-validation-export

Finally, export the reviewed alerts and the answers as a GeoPackage with one polygon per alert and a CSV table with one row per alert. Filter by review status before you export.

.. thumbnail:: ../_images/workflows/pyeo_forest_alerts/val_export_results.png
    :title: Export the reviewed alerts and the answers
    :group: pyeo-validation-export

8. Next steps
-------------

The change report and the validated alerts are now ready to use. To go further:

-   **Monitor a new period.** Duplicate the **Forest change alerts (PyEO)** recipe, set a new monitoring window and run the validation again.
-   **Compare parameters.** Duplicate the recipe and change the detection rules to see how the number and size of alerts changes.
-   **Monitor another site.** Replace the AOI and the training points, and repeat the workflow. Duplicating the whole chain of recipes saves time.
-   **Combine with other alert sources.** The validation app can read other alert formats alongside PyEO alerts. See :doc:`../modules/dwn/alert_module`.

Summary of the recipes and assets
---------------------------------

.. list-table::
    :header-rows: 1
    :widths: 25 35 40

    * - Stage
      - Product
      - Name or asset
    * - 2. Mosaic
      - Baseline optical mosaic
      - |ASSET_BRAZIL_BASELINE_MOSAIC|
    * - 3. Classification
      - Classification recipe
      - :code:`Classification_Brazil_MatoGrosso_2019`
    * - 4. PyEO Alerts
      - Recent imagery mosaic (optional)
      - |ASSET_BRAZIL_RECENT_MOSAIC|
    * - 4. PyEO Alerts
      - Change report
      - |ASSET_BRAZIL_CHANGE_REPORT|
    * - 5. Validation
      - Reviewed alerts
      - GeoPackage, CSV table, Word report and GIF timelapse

References
----------

Pacheco-Pascagaza, A. M., Gou, Y., Louis, V., Roberts, J. F., Rodríguez-Veiga, P., Bispo, P. da C., Espírito-Santo, F. D. B., Robb, C., Upton, C., Galindo, G., Cabrera, E., Cendales, I. P. P., Santiago, M. A. C., Negrete, O. C., Meneses, C., Iñiguez, M., & Balzter, H. (2022). Near real-time change detection system using Sentinel-2 and machine learning: A test for Mexican and Colombian forests. *Remote Sensing*, 14(3), 707. https://doi.org/10.3390/rs14030707

Reading, I., Bika, K., Drakesmith, T., McNeill, C., Cheesbrough, S., Byrne, J., & Balzter, H. (2024). Due diligence for deforestation-free supply chains with Copernicus Sentinel-2 imagery and machine learning. *Forests*, 15(4), 617. https://doi.org/10.3390/f15040617

Roberts, J. F., Mwangi, R., Mukabi, F., Njui, J., Nzioka, K., Ndambiri, J. K., Bispo, P. C., Espirito-Santo, F. D. B., Gou, Y., Johnson, S. C. M., Louis, V., Pacheco-Pascagaza, A. M., Rodriguez-Veiga, P., Tansey, K., Upton, C., Robb, C., & Balzter, H. (2022). Pyeo: A Python package for near-real-time forest cover change detection from Earth observation using machine learning. *Computers & Geosciences*, 167, 105192. https://doi.org/10.1016/j.cageo.2022.105192
