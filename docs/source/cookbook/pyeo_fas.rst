Forest change alerts (PyEO)
===========================
*Detect forest loss over time with the PyEO Forest Alerts recipe*

Overview
--------

Standard change detection gives one "before and after" view of land-cover change. The **Forest change alerts (PyEO)** recipe extends this by checking whether a change is consistent across a monitoring time series, and by summarizing the result in a change report. It is based on Python for Earth Observation (PyEO), an open-source Python library developed by the University of Leicester.

The recipe is one step of a longer chain. Before you use it, you need a baseline optical mosaic and a classification of that mosaic. After you use it, you validate the alerts with the **Deforestation alert analysis** app.

.. important::

    The step-by-step tutorial for the whole chain, including the settings of the **Forest change alerts (PyEO)** recipe, is now part of the SEPAL workflows. See :doc:`../workflows/pyeo_forest_alerts`.

Related articles
----------------

-   :doc:`../workflows/pyeo_forest_alerts`: the complete workflow, from accounts to validated alerts
-   :doc:`optical_mosaic`: build the baseline mosaic
-   :doc:`classification`: classify the baseline
-   :doc:`../modules/dwn/alert_module`: validate the alerts
