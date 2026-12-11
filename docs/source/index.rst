.. mdadash documentation master file, created by
   sphinx-quickstart on Thu Mar 15 13:55:56 2018.
   You can adapt this file completely to your liking, but it should at least
   contain the root `toctree` directive.

Welcome to `mdadash`_ documentation!
=====================================

`mdadash`_ is a browser-based real-time dashboard for monitoring, tracking and analyzing running MD simulations using the `streaming`_ interface of `MDAnalysis`_.

The dashboard provides an easy-to-use interface to monitor and control simulation progress. It provides several built-in analyses that can be easily added and customized to analyze running MD simulations via real-time plots. There is support for simple frame-local analyses as well as advanced time-dependent analyses like autocorrelations or lag-time dependent observables. In addition to built-in analyses, the dashboard provides a simple framework for researchers to add their own custom analyses through a Notebook interface directly from within the dashboard and customize it for their own use cases. There is also support to display live 3D visualization of the simulation as it progresses.

.. image:: _static/images/cover-image.png
   :alt: mdadash - MDAnalysis Dashboard

Features
========

- Support for `IMDv3`_ (``imd://``) as well as file based trajectories
- Multiple :doc:`built-in analysis <built_in_widgets>` widgets

   .. image:: _static/images/add-widget.png
      :alt: mdadash - Add Widget
      :width: 45%

- Customizable dashboard grid layout
- Real-time plots

  - Customizable inputs with real-time changes

- Simulation control

  - Connect / Disconnect / Pause / Resume

   .. image:: _static/images/simulation-control.png
      :alt: mdadash - Simulation Control

- Custom Code Widget

  - Add :mod:`custom <mdadash.backend.analyses.custom_code>` analysis code

   .. image:: _static/images/custom-code-widget.png
      :alt: mdadash - Custom Code Widget

- Custom Analysis Widgets

  - Customize built-in widgets
  - Add your own :doc:`custom analysis widgets <adding_custom_widgets>`
  - Notebook interface

   .. image:: _static/images/notebooks.png
      :alt: mdadash - Notebooks

- Live 3D visualization

  - Customizable selection
  - `Mol *`_ interface

   .. image:: _static/images/3d-view.png
      :alt: mdadash - 3D view

- Alerts

  - Notifications when conditions met
  - Ability to pause simulation for further analysis when conditions met

- Batching

  - Support for running widgets in :doc:`batch mode <batching>`
  - Support for buffered access and `AnalysisBase`_ based classes
  - Support for vectorized operations in a batch

- Parallelization

  - Support for running widgets in :doc:`parallel <parallelization>`
  - Support for shared memory to reduce serialization and de-serialization overheads

- Scalable :doc:`architecture <architecture>`

Source code and contributing instructions for this project can be found in the
GitHub Repository: https://github.com/MDAnalysis/mdadash.

.. toctree::
   :maxdepth: 2
   :caption: Contents:

   getting_started
   built_in_widgets
   adding_custom_widgets
   batching
   parallelization
   architecture
   api


Indices and tables
==================

* :ref:`genindex`
* :ref:`modindex`

.. _mdadash: https://github.com/MDAnalysis/mdadash
.. _streaming: https://docs.mdanalysis.org/stable/documentation_pages/coordinates/IMD.html
.. _MDAnalysis: https://www.mdanalysis.org
.. _IMDv3: https://imdclient.readthedocs.io/en/latest/protocol_v3.html
.. _Mol *: https://molstar.org/
.. _AnalysisBase: https://docs.mdanalysis.org/stable/documentation_pages/analysis/base.html#MDAnalysis.analysis.base.AnalysisBase
