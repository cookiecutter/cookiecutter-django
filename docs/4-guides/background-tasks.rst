.. _background-tasks:

Background Tasks (Celery and Flower)
====================================

.. index:: Celery, Flower, background tasks, task queue, Redis

Overview
--------

Cookiecutter Django uses Celery for background tasks when ``use_celery`` is enabled. A worker process executes queued tasks, Celery Beat handles periodic schedules, and Flower provides a web monitor in Docker setups.

Define tasks as ``@app.task`` functions in a ``tasks.py`` module inside any installed app and invoke them with ``.delay()`` or ``.apply_async()``. Celery autodiscovers task modules from ``INSTALLED_APPS``.

Both the broker and result backend use Redis, so a reachable Redis instance (the Docker ``redis`` service, or a local install for bare-metal development) is required whenever tasks do not run eagerly.

Default configuration
---------------------

``config/celery_app.py`` creates the Celery app named after your ``project_slug``, reads Django settings under the ``CELERY`` namespace, autodiscovers tasks, and forwards logs through Django's ``LOGGING`` configuration.

In ``config/settings/base.py`` (generated when ``use_celery`` is ``y``):

- ``CELERY_BROKER_URL`` and ``CELERY_RESULT_BACKEND`` use ``REDIS_URL`` (the ``redis`` host under Docker, ``localhost`` otherwise), with SSL options enabled automatically for ``rediss://`` URLs.
- Serialization is limited to JSON, extended results are enabled, and task expiration uses Celery's defaults.
- Soft and hard task time limits default to 60 and 300 seconds; update them in ``base.py`` to match your workload.
- ``CELERY_BEAT_SCHEDULER`` uses ``django-celery-beat`` so periodic schedules live in the database and can be edited in the Django admin.

Local development defaults:

- Bare metal: ``config/settings/local.py`` sets ``CELERY_TASK_ALWAYS_EAGER = True`` and ``CELERY_TASK_EAGER_PROPAGATES = True`` so tasks execute synchronously in the web process without starting a worker.
- Docker: ``local.yml`` runs ``celeryworker``, ``celerybeat``, and ``flower`` containers, and tasks execute asynchronously through Redis.
- Tests: ``config/settings/test.py`` runs tasks eagerly with propagation enabled.

Generation options
------------------

``use_celery``
    Enables or disables Celery. With ``n``, no Celery app, settings, dependencies, or Compose services are generated.

``use_docker``
    Adds the ``redis``, ``celeryworker``, ``celerybeat``, and ``flower`` services to Docker Compose. Without Docker, you run Redis and the worker processes yourself.

``timezone``
    Sets ``CELERY_TIMEZONE`` to match ``TIME_ZONE`` in ``base.py``.

``use_sentry``
    Adds ``CeleryIntegration`` to Sentry in production so task failures are reported alongside web errors. See :ref:`sentry`.

See also
--------

- :ref:`settings` for ``REDIS_URL`` and Flower credentials.
- :doc:`/2-local-development/developing-locally-docker` for running the Celery and Flower services locally.
- The `Celery documentation <https://docs.celeryq.dev>`_ for task signatures, retries, and routing.
