.. _project-stack:

Project Stack and Split Settings
================================

.. index:: Django, Python, PostgreSQL, uv, split settings

What users should know
----------------------

A generated project targets Django 6.0 on Python 3.14, uses PostgreSQL as
its only supported database, and manages dependencies with uv. These are
starting points, not immutable choices: the generated ``pyproject.toml``
and ``uv.lock`` pin the resolved versions, so upgrades are a normal
``uv`` operation once the project is yours.

Settings are split across four files under ``config/settings/``:

``base.py``
    Shared defaults for every environment: installed apps, middleware,
    database, templates, authentication and allauth configuration.

``local.py``
    Development only. Sets ``DEBUG = True``, allows localhost hosts, uses
    an in-memory cache, adds django-debug-toolbar and django-extensions,
    and routes email to the console or to a local mail catcher. See
    :ref:`email` and :ref:`security`.

``test.py``
    Used by pytest (``--ds=config.settings.test``). Swaps in a fast
    password hasher and the in-memory email backend, and enables template
    debugging. Nothing in here is suitable for production.

``production.py``
    Deployment only. Requires secrets from the environment, turns on the
    security settings described in :ref:`security`, uses Redis for
    caching, and wires up cloud storage, the mail service backend and
    optional Sentry. See :ref:`settings` for the full environment
    variable table.

Which file is active is controlled by ``DJANGO_SETTINGS_MODULE`` (for
example ``config.settings.production``), not by editing imports.

Default configuration
---------------------

Python
    ``requires-python = "==3.14.*"`` in the generated ``pyproject.toml``,
    with a matching ``.python-version`` file.

Django
    Declared in ``[project].dependencies`` and resolved to the version
    pinned in ``uv.lock``. The generated project's pre-commit hook runs
    ``django-upgrade`` with ``--target-version 6.0``.

PostgreSQL
    ``config/settings/base.py`` reads ``DATABASE_URL`` when it is set,
    and otherwise builds the connection from ``POSTGRES_DB``,
    ``POSTGRES_USER``, ``POSTGRES_PASSWORD``, ``POSTGRES_HOST`` and
    ``POSTGRES_PORT``. ``ATOMIC_REQUESTS`` is enabled for every request.
    With Docker the database runs in the ``postgres`` service; without
    Docker you provide the server yourself.

Dependencies
    Declared with uv in ``pyproject.toml`` (runtime dependencies plus a
    ``dev`` dependency group) and locked in ``uv.lock``. Install them
    with ``uv sync`` locally or let the Docker image build do it.

Generation options that affect this feature
-------------------------------------------

``postgresql_version``
    Selects PostgreSQL 14, 15, 16, 17 or 18. It sets the Docker image
    tag in ``compose/production/postgres/Dockerfile`` and the service
    image in the generated GitHub Actions workflow. It has no effect on
    a database you run yourself outside Docker.

``use_docker``
    Decides whether PostgreSQL (and everything else) runs in containers
    or on your host.

``windows``
    Changes the default ``POSTGRES_HOST`` to ``localhost`` for bare-metal
    development on Windows, and adjusts a couple of development settings.

``timezone``
    Sets ``TIME_ZONE`` in ``base.py``. It also becomes the Celery
    timezone when Celery is enabled; see :ref:`celery`.

``debug``
    Template-development flag for Cookiecutter Django itself. It does
    not change the generated project's ``DEBUG`` setting.

``keep_local_envs_in_vcs``
    Controls whether the generated ``.envs/.local/`` files are kept in
    version control, which matters for Docker projects shared by a team.

See also
--------

- :ref:`Project Generation Options <template-options>` for every prompt.
- :ref:`settings` for each environment variable and its defaults.
- :ref:`Security <security>` for the production hardening in
  ``production.py``.
