.. _whitenoise:

Serving Static Files with WhiteNoise
====================================

.. index:: WhiteNoise, static files

Overview
--------

By default, production static files are served from cloud object storage (or nginx when no cloud provider is configured). Enabling WhiteNoise lets Django serve the files collected into ``STATIC_ROOT`` directly, compressed and hashed for cache busting, without needing a separate static-file host or bucket.

Default configuration
---------------------

When ``use_whitenoise`` is ``y``:

- ``whitenoise.middleware.WhiteNoiseMiddleware`` is inserted in ``MIDDLEWARE`` right after ``SecurityMiddleware``.
- In production, ``STORAGES["staticfiles"]`` uses ``whitenoise.storage.CompressedManifestStaticFilesStorage``. Media uploads (``STORAGES["default"]``) still go to your ``cloud_provider`` bucket or the local filesystem.
- ``STATIC_URL`` remains ``/static/`` and ``collectfasta`` is not installed.
- In local development, ``whitenoise.runserver_nostatic`` is prepended to ``INSTALLED_APPS`` so ``runserver`` serves fresh files directly.

Run ``manage.py collectstatic`` during deployment so WhiteNoise has the collected static files to serve.

Generation options
------------------

``use_whitenoise``
    Main switch enabling or disabling WhiteNoise static-file serving.

``cloud_provider``
    When WhiteNoise is enabled, the cloud provider stores media uploads only and static files are served by Django. When disabled, static files are served from AWS, GCP, or Azure. See :ref:`cloud-storage`.

``frontend_pipeline``
    When combined with Django Compressor, WhiteNoise requires offline compression (``COMPRESS_OFFLINE = True``) in production, which the generated settings configure automatically. See :ref:`frontend-pipeline`.

``use_docker``
    When neither a cloud provider nor WhiteNoise is selected, the production nginx service serves media files; WhiteNoise only changes static-file serving.

See also
--------

- :ref:`cloud-storage` for bucket-based static serving and bucket policies.
- :ref:`settings` for storage environment variables.
- The `WhiteNoise documentation <https://whitenoise.readthedocs.io>`_ for caching and compression options.
