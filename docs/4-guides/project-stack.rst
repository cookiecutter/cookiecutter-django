.. _project-stack:

Project Stack and Split Settings
================================

.. index:: Django, Python, PostgreSQL, uv, split settings

Overview
--------

A generated project targets Django 6.0 on Python 3.14, uses PostgreSQL as its database, and manages dependencies with uv. Resolved versions are pinned in the generated ``pyproject.toml`` and ``uv.lock``, and can be updated with standard ``uv`` commands.

Settings are split across four modules under ``config/settings/``:

``base.py``
    Shared defaults for all environments: installed apps, middleware, database, templates, authentication, and django-allauth settings.

``local.py``
    Local development settings. Sets ``DEBUG = True``, allows localhost hosts, configures an in-memory cache, adds ``django-debug-toolbar`` and ``django-extensions``, and sends email to the console or a local mail catcher. See :ref:`email` and :ref:`security`.

``test.py``
    Used by pytest (``--ds=config.settings.test``). Uses a fast password hasher and the in-memory email backend, and enables template debugging. Do not use this module in production.

``production.py``
    Deployment settings. Reads required secrets from the environment, enables the HTTPS and cookie protections described in :ref:`security`, configures Redis caching, and wires up cloud storage, the mail provider backend, and optional Sentry. See :ref:`settings` for the full environment variable list.

Select the active module with ``DJANGO_SETTINGS_MODULE`` (for example, ``config.settings.production``).

Default configuration
---------------------

Python
    ``requires-python = "==3.14.*"`` in the generated ``pyproject.toml``, paired with ``.python-version``.

Django
    Listed in ``[project].dependencies`` and locked in ``uv.lock``. The pre-commit configuration runs ``django-upgrade`` with ``--target-version 6.0``.

PostgreSQL
    ``config/settings/base.py`` reads ``DATABASE_URL`` when set, and otherwise builds the connection from ``POSTGRES_DB``, ``POSTGRES_USER``, ``POSTGRES_PASSWORD``, ``POSTGRES_HOST``, and ``POSTGRES_PORT``. ``ATOMIC_REQUESTS`` is enabled for all requests. Docker setups provide a ``postgres`` service; bare-metal setups expect a local PostgreSQL server.

Dependencies
    Declared in ``pyproject.toml`` (runtime dependencies plus a ``dev`` group) and locked in ``uv.lock``. Run ``uv sync`` locally or let the Docker build install them.

Generation options
------------------

``postgresql_version``
    Selects PostgreSQL 14, 15, 16, 17, or 18. Sets the image tag in ``compose/production/postgres/Dockerfile`` and the CI service image. Does not affect an external database you manage yourself.

``use_docker``
    Controls whether PostgreSQL and supporting services run in Docker Compose containers or on the host.

``windows``
    Defaults ``POSTGRES_HOST`` to ``localhost`` for bare-metal Windows development and adjusts Windows-specific development settings.

``timezone``
    Sets ``TIME_ZONE`` in ``base.py`` and ``CELERY_TIMEZONE`` when Celery is enabled. See :ref:`background-tasks`.

``debug``
    Template-development flag for Cookiecutter Django itself; it does not change ``DEBUG`` in the generated project.

``keep_local_envs_in_vcs``
    Controls whether ``.envs/.local/`` is tracked in version control.

See also
--------

- :ref:`Project Generation Options <template-options>` for every prompt.
- :ref:`settings` for environment variables and defaults.
- :ref:`Security <security>` for production defaults in ``production.py``.
