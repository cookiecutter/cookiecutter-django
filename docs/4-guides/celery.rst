.. _celery:

Celery and Flower
=================

.. index:: Celery, Flower, task queue, Redis

What users should know
----------------------

Celery is the template's background-task system. When it is enabled, a
worker process executes tasks in the background, Celery Beat schedules
periodic tasks, and (in Docker setups) Flower provides a web monitor for
the queue. Tasks are defined like any Django code: put ``@app.task``
functions in a ``tasks.py`` module inside your app and call them with
``.delay()`` or ``.apply_async()``; Celery autodiscovers task modules
from installed apps.

The broker and the result backend are both Redis in every environment,
so a reachable Redis (the Docker ``redis`` service, or a local install
for bare-metal development) is required as soon as tasks stop running
eagerly.

Default configuration
---------------------

``config/celery_app.py`` creates the Celery app named after your
``project_slug``, loads Django settings with the ``CELERY`` namespace,
autodiscovers tasks, and routes logging through your Django ``LOGGING``
configuration.

In ``config/settings/base.py`` (only rendered when ``use_celery`` is
``y``):

- ``CELERY_BROKER_URL`` and ``CELERY_RESULT_BACKEND`` are ``REDIS_URL``
  (the ``redis`` host under Docker, ``localhost`` otherwise), with SSL
  options added automatically for ``rediss://`` URLs.
- Serializers are restricted to JSON, results are extended, and finished
  tasks expire after the Celery defaults the template leaves in place.
- Soft and hard task time limits are 60 and 300 seconds; adjust them in
  ``base.py`` per project, they are marked TODO in the template.
- ``CELERY_BEAT_SCHEDULER`` is the django-celery-beat database scheduler,
  so periodic tasks are stored in the database and editable from the
  Django admin.

Local behaviour differs on purpose:

- Bare metal: ``config/settings/local.py`` sets
  ``CELERY_TASK_ALWAYS_EAGER = True`` (with propagation), so tasks run in
  the web process and you can develop without a broker. Set it to
  ``False`` and start a worker with
  ``uv run celery -A config.celery_app worker --loglevel=info`` to use
  Redis locally; see the Celery section of
  :doc:`Developing Locally </2-local-development/developing-locally>`.
- Docker: ``docker-compose.local.yml`` runs ``celeryworker``,
  ``celerybeat`` and ``flower`` services, and tasks run through the real
  broker by default. See :ref:`CeleryTasks` in the Docker guide.

Flower
------

Flower only ships in Docker setups. In local Docker it is published on
port 5555; in production it sits behind Traefik over HTTPS. It is
protected by HTTP basic auth from the ``CELERY_FLOWER_USER`` and
``CELERY_FLOWER_PASSWORD`` environment variables in the generated
``.envs`` files: change them before exposing the service anywhere.
Details and credentials are covered in :ref:`CeleryFlower`.

Generation options that affect this feature
-------------------------------------------

``use_celery``
    The master switch. With ``n`` none of the Celery settings, app,
    Docker services or Flower configuration are generated.

``use_docker``
    Decides whether worker, beat and Flower run as Compose services and
    whether tasks default to eager mode in local development, and
    whether Flower is installed at all.

``timezone``
    Becomes ``CELERY_TIMEZONE`` when ``USE_TZ`` is on.

``use_sentry``
    Adds the Celery Sentry integration in production when both options
    are enabled. See :ref:`sentry`.

``use_async``
    Independent of Celery: it switches the web server to ASGI/Uvicorn,
    while Celery remains the background worker. See :ref:`websocket`.

See also
--------

- :ref:`settings` for ``REDIS_URL`` and the Flower variables.
- :doc:`Deployment with Docker </3-deployment/deployment-with-docker>` for the
  production services and scaling workers.
- The `Celery documentation <https://docs.celeryq.dev/en/stable/>`_ for
  task design beyond the defaults above.
