.. _sentry:

Error Logging with Sentry
=========================

.. index:: Sentry, error logging, logging

Overview
--------

When ``use_sentry`` is enabled, ``config/settings/production.py`` initializes the Sentry SDK with Django, logging, Redis, and (if enabled) Celery integrations. Unhandled exceptions and log records at ``logging.ERROR`` and above are sent as Sentry events, while lower log levels are attached as breadcrumbs.

By default, user PII and HTTP request bodies are not sent to Sentry. Review those SDK options before changing them if your project has privacy requirements.

Default configuration
---------------------

Production requires ``SENTRY_DSN`` in the environment; startup fails if it is missing. Optional variables:

``SENTRY_ENVIRONMENT``
    Defaults to ``production``.

``SENTRY_TRACES_SAMPLE_RATE``
    Defaults to ``0.0`` (performance tracing disabled until you raise it).

``DJANGO_SENTRY_LOG_LEVEL``
    Breadcrumb log level, defaulting to ``logging.INFO``.

Notable behavior:

- Enabling Sentry replaces the default production ``LOGGING`` config (console plus admin emails on HTTP 500) with a Sentry-configured setup using ``disable_existing_loggers = True``. Add an email handler back manually if you still want 500 emails.
- Sentry is only initialized in ``production.py``. Local development keeps the console logging from ``base.py``.

Generation options
------------------

``use_sentry``
    Enables or disables Sentry. With ``n``, the Sentry SDK dependency and configuration block are omitted and the default admin-email logging is used.

``use_celery``
    Adds ``CeleryIntegration`` so background task errors are also reported to Sentry.

``use_docker``, ``use_heroku``
    Determine where ``SENTRY_DSN`` is configured (``.envs/.production/.django`` for Docker, or config vars / the Sentry add-on on Heroku) without changing the SDK setup.

See also
--------

- :ref:`settings` for Sentry environment variables.
- :doc:`/3-deployment/deployment-with-docker` for sending a test event.
- The `Sentry Python documentation <https://docs.sentry.io/platforms/python/>`_ for additional integrations and sampling options.
