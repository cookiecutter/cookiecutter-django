.. _sentry:

Error Logging with Sentry
=========================

.. index:: Sentry, error logging, logging

What users should know
----------------------

Sentry is optional error tracking for production. When enabled, the
generated project initialises the Sentry SDK in
``config/settings/production.py`` with Django, logging, Redis and (when
present) Celery integrations. Errors are sent as events, messages at
``logging.ERROR`` and above become Sentry issues, and lower levels are
kept as breadcrumbs on those events.

Sentry receives data about your users and requests, so the template
turns off collection of user details and HTTP bodies by default. Review
that choice before enabling it on a project with stricter privacy needs.

Default configuration
---------------------

Production requires ``SENTRY_DSN`` in the environment; without it the
settings module raises an error at startup. Related variables:

``SENTRY_ENVIRONMENT``
    Defaults to ``production``.

``SENTRY_TRACES_SAMPLE_RATE``
    Defaults to ``0.0``, so performance tracing is off unless you opt in
    and raise the sample rate.

``DJANGO_SENTRY_LOG_LEVEL``
    Level used for breadcrumbs, defaulting to ``logging.INFO``.

Two consequences to be aware of:

- The production ``LOGGING`` configuration changes shape when Sentry is
  on. The plain setup (console handler plus email to the admins on HTTP
  500) is replaced by a Sentry-oriented one with ``disable_existing_loggers``
  enabled. If you rely on admin emails for 500s, keep that in mind or add
  the handler back yourself.
- Sentry is only initialised in ``production.py``. Local development
  keeps the console logging from ``base.py``, so no events leak from your
  laptop unless you wire the SDK up locally yourself.

Generation options that affect this feature
-------------------------------------------

``use_sentry``
    The master switch. With ``n``, no SDK dependency or Sentry block is
    generated and the email-admins logging described above is used.

``use_celery``
    Adds ``CeleryIntegration`` to the Sentry integrations when both
    options are enabled, so task failures are reported too.

``use_docker``, ``use_heroku``
    Do not change the SDK setup. They only change where you set
    ``SENTRY_DSN``: the ``.envs/.production/.django`` file for Docker,
    or platform config (or the Sentry add-on) on Heroku. The deployment
    guides cover both.

See also
--------

- :ref:`settings` for the Sentry rows of the environment variable table.
- :doc:`/3-deployment/deployment-with-docker` for sending a test event
  with ``logging.error(...)`` and ``extra`` context.
- The `Sentry Python documentation <https://docs.sentry.io/platforms/python/>`_
  for integrations and sampling beyond the generated defaults.
