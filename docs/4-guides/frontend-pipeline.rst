.. _frontend-pipeline:

Frontend Pipeline and Bootstrap 5
=================================

.. index:: frontend, Bootstrap, Gulp, Webpack, Django Compressor, Sass

Overview
--------

Every generated project uses Bootstrap 5 and ``django-crispy-forms`` (``crispy_bootstrap5``). The ``frontend_pipeline`` option controls how CSS and JavaScript are loaded or built: directly from a CDN, compressed inside Django, or compiled with Gulp or Webpack. ``templates/base.html`` includes the corresponding template blocks for the chosen option.

Default configuration
---------------------

``None``
    Loads Bootstrap 5.3.9 CSS and JS from cdnjs (with SRI hashes) and serves ``static/css/project.css`` and ``static/js/project.js`` directly. Requires no Node.js or build step.

``Django Compressor``
    Loads Bootstrap from the CDN and wraps your project's CSS and JS in ``{% compress %}`` blocks via ``django-compressor``. Production enables ``COMPRESS_ENABLED`` with gzip storage when no cloud provider is set, staticfiles storage when one is set, and offline compression when WhiteNoise is enabled. Some platforms require running ``manage.py compress`` during deployment; see the PythonAnywhere guide.

``Gulp``
    Installs ``bootstrap`` from npm and compiles it with your Sass files. ``gulpfile.mjs`` defines build, Sass compilation, and live-reload tasks, writing minified assets such as ``project.min.css`` and ``vendors.min.js`` referenced from ``base.html``.

``Webpack``
    Installs ``bootstrap`` from npm, bundles assets with Webpack (``webpack/common.config.js``, ``dev.config.js``, and ``prod.config.js``), and loads them through ``django-webpack-loader`` (``{% render_bundle %}`` and ``webpack-stats.json``) from ``webpack_bundles/``.

With Gulp or Webpack, edit ``<project_slug>/static/sass/custom_bootstrap_vars.scss`` to override Bootstrap Sass variables; it is imported before Bootstrap in ``project.scss``. The generated ``package.json`` targets Node 26.5 or later (``engines.node``).

Generation options
------------------

``frontend_pipeline``
    Selects ``None``, ``Django Compressor``, ``Gulp``, or ``Webpack``.

``use_docker``
    Adds a ``node`` Compose service for Gulp or Webpack builds. Bare-metal projects use your host Node.js installation.

``use_whitenoise``
    Serves static files from Django instead of a cloud bucket, and enables offline compression when combined with Django Compressor. See :ref:`whitenoise`.

``cloud_provider``
    When set and WhiteNoise is disabled, ``collectstatic`` uploads built assets (including Compressor or Webpack output) to the bucket. See :ref:`cloud-storage`.

``use_async``
    Runs Uvicorn for local development; Gulp and Webpack live reload continue to work as usual. See :ref:`websocket`.

See also
--------

- :doc:`/2-local-development/developing-locally` and :doc:`/2-local-development/developing-locally-docker` for install and watch commands per pipeline.
- :ref:`settings` for ``COMPRESS_ENABLED`` and webpack loader defaults.
- The `Bootstrap v5 documentation <https://getbootstrap.com/docs/5.3/>`_ and `django-crispy-forms documentation <https://django-crispy-forms.readthedocs.io>`_.
