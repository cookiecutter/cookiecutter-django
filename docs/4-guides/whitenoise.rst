.. _whitenoise:

Serving Static Files with WhiteNoise
====================================

.. index:: WhiteNoise, static files

What users should know
----------------------

By default, static files in production are served from your cloud
provider's object storage (or by nginx when neither applies). WhiteNoise
is the alternative: Django itself serves the files collected into
``STATIC_ROOT``, compressed with a manifest for cache-busting. That makes
a project deployable to a platform with no separate static-file service
and no bucket, at the cost of the app process serving every asset.

Default configuration
---------------------

When ``use_whitenoise`` is ``y``:

- ``whitenoise.middleware.WhiteNoiseMiddleware`` is added to
  ``MIDDLEWARE`` right after Django's security middleware.
- In production, the ``staticfiles`` entry of ``STORAGES`` uses
  ``whitenoise.storage.CompressedManifestStaticFilesStorage``. User
  uploads (``default`` storage) are unaffected: they still go to the
  cloud bucket if a ``cloud_provider`` is set, or to the filesystem
  otherwise.
- ``STATIC_URL`` stays ``/static/`` instead of pointing at the bucket,
  and the collectfasta fast-path for bucket uploads is not installed.
- In local development, ``whitenoise.runserver_nostatic`` is prepended
  to ``INSTALLED_APPS`` so ``runserver`` keeps serving fresh files
  itself instead of through WhiteNoise.

Run ``manage.py collectstatic`` as part of deployment, exactly as with
any other static setup; WhiteNoise serves what that command collected.

Generation options that affect this feature
-------------------------------------------

``use_whitenoise``
    The master switch described above.

``cloud_provider``
    With WhiteNoise on, the provider only stores media uploads; static
    files no longer go to the bucket. With it off, static files follow
    the provider (AWS, GCP or Azure) instead. See :ref:`cloud-storage`.

``frontend_pipeline``
    Independent build step, but with Django Compressor WhiteNoise
    requires offline compression (``COMPRESS_OFFLINE = True``) in
    production, which the generated settings already handle. See
    :ref:`frontend-pipeline`.

``use_docker``
    With neither a cloud provider nor WhiteNoise, production media is
    served by the nginx service; WhiteNoise changes only static files,
    so check the deployment guide for the media story on your platform.

See also
--------

- :ref:`cloud-storage` for the bucket-based alternative and the bucket
  policy your ``static/`` prefix needs.
- :ref:`settings` for the storage-related environment variables.
- The `WhiteNoise documentation <https://whitenoise.readthedocs.io>`_
  for cache and compression options beyond the generated defaults.
