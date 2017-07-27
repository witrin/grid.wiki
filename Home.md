==============
Grid Component
==============

Generic and reusable component refactoring the page module using the `FormEngine <https://docs.typo3.org/typo3cms/CoreApiReference/ApiOverview/FormEngine/>`_ and `Fluid <https://github.com/TYPO3/Fluid>`_.

Terms
========

The terms introduced with this component reflect its independence of the underlining relations:

* **Grid item** - The matter in question which can be any `managed relation <https://docs.typo3.org/typo3cms/InsideTypo3Reference/CoreArchitecture/Database/DatabaseStructure/>`_.
* **Grid container** - Any managed relation which holds the grid items and thus define their boundaries.
* **Grid template** - Divides the grid container’s space into grid areas, into which the grid items can be placed.

In case of the page module the grid container is a page and its grid items are the content elements of this page. The grid template however is the backend layout whereby the grid areas are the page columns.

Status
======

This section reflects the status and planned work in progress. It is a live document and will be updated as work progresses, features are added, changed or removed, and as work on feature progresses.

.. list-table::
   :widths: 8 2 2
   :header-rows: 1

   * - Epic
     - Implementation
     - Tests
   * - `Render a grid template <features/render-a-grid-template>`_
     - partially
     - missing
   * - `Render grid template overlays <features/render-grid-template-overlays>`_
     - partially
     - missing
   * - `Render a grid item <features/render-a-grid>`_
     - partially
     - missing
   * - `Filter grid items <feature/filter-grid-items>`_
     - missing
     - missing
   * - `Create a grid item <feature/create-a-grid-item>`_
     - partially
     - missing
   * - `Translate a grid area <feature/create-a-grid-area>`_
     - partially
     - missing
   * - `Paste grid items <feature/paste-grid-items>`_
     - missing
     - missing
