Class change
============
*Build a class change map between two categorical maps that share the same legend with the Class change recipe*

Overview
--------

Often, we want to build the class change map between two categorical maps that share the same legend. If the two images are taken at different times, this can help us understand how the vegetation classification has evolved between two dates. It can be tedious to build the new legend (forest -> forest, forest -> urban, etc.) and manually write the rules to identify each class. SEPAL will automatically build the legend of the resulting categorical map from the initial legend and compute all pixels automatically.

.. note::

    This recipe is not computationally demanding; you can safely reuse the recipe without exporting other recipes. It will not slow down downstream processes.

Start
-----

Once the **Class change** recipe is selected, SEPAL will present the **Process** in a new tab (see **1** in figure below).

**Parameters** will open in the lower-right side of your screen (2).

.. thumbnail:: ../_images/cookbook/class_change/landing.png
    :group: recipe_class_change
    :title: The landing page of the **Class change** recipe.

The first step is to change the name of the recipe. This name will be used to name your files and recipes in **SEPAL folders**. Use the best-suited convention for your need. Simply double-click the tab and enter a new name (it will default to :code:`Class_change_<now>`).

.. thumbnail:: ../_images/cookbook/class_change/default_title.png
    :title: Class change default title
    :width: 49%

.. thumbnail:: ../_images/cookbook/class_change/title.png
    :title: Class change modified title
    :width: 49%

Parameters
----------

In the lower-right corner, the following four tabs are available, allowing users to customize the class change to their needs:

-   :guilabel:`FRM`: the source categorical image
-   :guilabel:`TO`: the destination categorical image
-   :guilabel:`LEG`: the legend of the transition classes
-   :guilabel:`OPT`: the optional parameters of the recipe

.. thumbnail:: ../_images/cookbook/class_change/parameters.png
    :group: recipe_class_change
    :title: The four tabs to set up SEPAL **Class change** recipe

Select images
^^^^^^^^^^^^^

The first step is to select the two images to compare. Since :guilabel:`FRM` and :guilabel:`TO` have the same interface, they will be described together.

Select a categorical image, which can be a classification recipe or any categorical asset from your Google Earth Engine (GEE) account. In both cases, you'll need to select the band to use for the transition and the legend.

If the selected asset/recipe is a **Classification** recipe (or its export), the legend will be automatically generated with the metadata of the file. If it's not, you'll need to upload it manually.

Select :btn:`fa-solid fa-pen-to-square` to open the **Legend editing** tool. It's the same as the one described in the **Classification** recipe (see :doc:`classification`).

.. thumbnail:: ../_images/cookbook/class_change/from.png
    :group: recipe_class_change
    :width: 49%
    :title: The **from** image selection (in this example, a **Classification** recipe forest/non-forest [FNF] for the year 2020)

.. thumbnail:: ../_images/cookbook/class_change/to.png
    :group: recipe_class_change
    :width: 49%
    :title: The **to** image selection (in this example, a **Classification** recipe forest/non-forest [FNF] for the year 2021)

Customize legend
^^^^^^^^^^^^^^^^

Once both **from** and **to** images are selected, SEPAL will build a transition classification legend based on the registered legend in the two parameter images. The color and the values can be modified.

.. thumbnail:: ../_images/cookbook/class_change/legend.png
    :group: recipe_class_change
    :title: The generated transition legend from an FNF to another FNF classification (the color has been modified)

.. thumbnail:: ../_images/cookbook/class_change/results.png
    :group: recipe_class_change
    :title: The resulting image with the transition class from 2021 to 2022

Options
^^^^^^^

If the selected asset is from a SEPAL classification, it will embed a probability value for each classified pixel. SEPAL will propose clever map transitioning based on these values.

For example, a high-confidence forest pixel changes into a low-confidence non-forest pixel. The change will be taken into account only if the minimum confidence is reached by the **to** pixel. By default, no filtering is performed and the slider is set to 0.

.. note::

    If the classified images are from other sources, the probability won't be available and the transition will be applied without verification.

.. thumbnail:: ../_images/cookbook/class_change/option.png
    :group: recipe_class_change
    :title: The confidence option of the transition evaluation

Analysis
--------

Export
^^^^^^

.. important::

    You cannot export a recipe as an asset or a :code:`.tif` file without a small computation quota. If you are a new user, see :doc:`../setup/resource`. When your SEPAL budget is not sufficient, the :btn:`<fa-solid fa-cloud-arrow-down>` button is disabled; hover over it to see why.

Select the :icon:`fa-solid fa-cloud-arrow-down` tab to open the **Retrieve** pane, where you can select the **Exportation parameters**.

.. thumbnail:: ../_images/cookbook/class_change/export.png
    :title: The last pane of the **Class change** recipe: the exportation
    :group: recipe_class_change


Bands
"""""

Select the band to export in the recipe. You will have access to :guilabel:`transition` (the new class change values) and :guilabel:`confidence`, if you selected **Classification recipe assets**.

Scale
"""""

The default scale is **30 m**. Requesting a smaller scale than the native resolution of the data (e.g. 10 m for Sentinel-2, 30 m for Landsat) will not improve the quality of the output, just its size.

Destination
"""""""""""

A class change can be exported to a :guilabel:`Google Earth Engine asset`, :guilabel:`Google Drive` or your :guilabel:`SEPAL workspace`. For the settings of each destination, see the :doc:`Export destinations page <../feature/destination>`.

Select :guilabel:`Retrieve` to start the export process.

Exportation status
""""""""""""""""""

Follow the export in the **Tasks** tab (lower-left corner). For more information, see :doc:`../feature/tasks`.

Access
""""""

Once the export to the SEPAL workspace is complete, you can access the data in your SEPAL folders. By default, the data are stored in the :code:`downloads` folder using the following format:

.. code-block::

    .
    └── downloads/
        └── <recipe name>/
            ├── <prefix>-<gee tile id>.tif
            ├── <prefix>-<gee tile id>.tif
            ├── ...
            ├── <prefix>-<gee tile id>.tif
            └── <prefix>.vrt

.. note::

    Understanding how images are stored in a class change is only required if you want to manually use them. The SEPAL applications are bound to this tiling system and can digest the information for you.

The data are stored in a folder named after the recipe. Large images are too big to be exported as a single file, so they are divided into smaller tiles (:code:`.tif` files), which are brought back together by a :code:`<prefix>.vrt` file, where :code:`<prefix>` is the **Filename prefix** (by default, the recipe name).

.. tip::

    The full folder, with all its files, is required to read the :code:`.vrt` file.

.. important::

    Now that you have exported the class change to your SEPAL workspace, it can be downloaded to your computer using `file exchange options <../setup/filezilla.html>`__ or used in other SEPAL workflows.

