.. _frontend-pipeline:

Frontend Pipeline and Bootstrap 5
=================================

.. index:: frontend, Bootstrap, Gulp, Webpack, Django Compressor, Sass

What users should know
----------------------

Every generated project renders with Bootstrap v5 and django-crispy-forms
(``crispy_bootstrap5``), but how CSS and JavaScript reach the browser
depends on the ``frontend_pipeline`` prompt. The choice is about where
assets are built: in the browser from a CDN, inside Django, or by a
JavaScript build tool. ``templates/base.html`` already contains the
matching blocks for each option.

Default configuration
---------------------

``None``
    Bootstrap CSS and JS are loaded from the cdnjs CDN (version 5.3.9,
    with SRI hashes) and the project's own ``static/css/project.css`` and
    ``static/js/project.js`` are served as-is. There is no build step and
    no Node.js requirement.

``Django Compressor``
    Bootstrap still comes from the CDN, but your project's CSS and JS in
    ``base.html`` are wrapped in ``{% compress %}`` blocks and combined
    and minified by django-compressor. In production compression is
    enabled by default (``COMPRESS_ENABLED``), with gzip storage when no
    cloud provider is selected, the staticfiles storage backend when one
    is, and offline compression when WhiteNoise serves static files.
    Running ``manage.py compress`` is part of deployment on some
    platforms; see the PythonAnywhere guide.

``Gulp``
    Bootstrap is installed from npm (``bootstrap`` in ``package.json``)
    and compiled with your Sass. ``gulpfile.mjs`` provides the build,
    Sass compilation and live-reload tasks, outputting minified files
    such as ``project.min.css`` and ``vendors.min.js`` that
    ``base.html`` references directly.

``Webpack``
    Bootstrap also comes from npm, bundled by Webpack
    (``webpack/common.config.js``, ``dev.config.js`` and
    ``prod.config.js``) and loaded in templates through
    django-webpack-loader's ``{% render_bundle %}`` tag with backend
    ``webpack-stats.json``. The bundle directory is ``webpack_bundles/``.

With Gulp or Webpack, customise Bootstrap by editing
``<project_slug>/static/sass/custom_bootstrap_vars.scss``; it is imported
before Bootstrap in ``project.scss``, so variable changes recompile in
real time during development. The generated ``package.json`` requires
Node 26.5 or later (``engines.node``).

Generation options that affect this feature
-------------------------------------------

``frontend_pipeline``
    The deciding option: ``None``, ``Django Compressor``, ``Gulp`` or
    ``Webpack``.

``use_docker``
    Adds a ``node`` Compose service for Gulp/Webpack so the build runs in
    a container; bare-metal projects use your local Node.js instead. The
    setup steps for both are in the local development guides; see the
    ``bare-metal-webpack-gulp`` section referenced there.

``use_whitenoise``
    Serves the built static files from the app instead of a cloud bucket,
    and forces offline compression when combined with Django Compressor.
    See :ref:`whitenoise`.

``cloud_provider``
    When set and WhiteNoise is off, ``collectstatic`` output (including
    Compressor or Webpack bundles) is uploaded to the bucket. See
    :ref:`cloud-storage`.

``use_async``
    Switches the development server to Uvicorn; with Gulp/Webpack the
    live-reload setup still applies. See :ref:`websocket`.

See also
--------

- :doc:`/2-local-development/developing-locally` and
  :doc:`/2-local-development/developing-locally-docker` for the exact
  install and watch commands per pipeline.
- :ref:`settings` for ``COMPRESS_ENABLED`` and the webpack loader
  defaults.
- The `Bootstrap v5 documentation <https://getbootstrap.com/docs/5.3/>`_
  and the `django-crispy-forms documentation
  <https://django-crispy-forms.readthedocs.io>`_ for the form rendering
  this pipeline ships with.
