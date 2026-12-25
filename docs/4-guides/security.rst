.. _security:

Security Defaults
=================

.. index:: security, HTTPS, HSTS, SSL, passwords

What users should know
----------------------

The template is secure by default in production, and deliberately relaxed
in local development. Almost all of that behaviour lives in the generated
``config/settings/production.py``: the hardening is already written, and
your job is mainly to supply the environment variables it requires and to
serve the site over HTTPS.

Default configuration
---------------------

In ``production.py``:

- ``DJANGO_SECRET_KEY`` and ``DJANGO_ADMIN_URL`` are read with no default,
  so the project refuses to start until you set them. Generate a long
  random secret, and consider a hard-to-guess admin path. The
  :ref:`settings` page lists every required variable.
- ``DJANGO_ALLOWED_HOSTS`` defaults to your ``domain_name``.
- HTTPS is assumed to be terminated in front of Django (by Traefik, nginx,
  a cloud load balancer or the platform itself), signalled through
  ``SECURE_PROXY_SSL_HEADER``. On that basis,
  ``SECURE_SSL_REDIRECT`` defaults to ``True``.
- Session and CSRF cookies are ``Secure`` and use the ``__Secure-``
  name prefix.
- HSTS is on: ``SECURE_HSTS_INCLUDE_SUBDOMAINS`` and
  ``SECURE_HSTS_PRELOAD`` default to ``True``. ``SECURE_HSTS_SECONDS``
  is shipped as 60 seconds with a comment in the template telling you to
  raise it (to 518400) only once the short value is proven to work.
  Treat that as a rollout step, not a detail to skip.
- ``SECURE_CONTENT_TYPE_NOSNIFF`` defaults to ``True``.

In ``base.py`` (every environment):

- ``SESSION_COOKIE_HTTPONLY`` and ``CSRF_COOKIE_HTTPONLY`` are ``True``
  and ``X_FRAME_OPTIONS`` is ``DENY``.
- Passwords are hashed with Argon2 first, falling back to the PBKDF2
  variants and BCrypt, and the standard Django password validators
  (similarity, minimum length, common, numeric) are enabled. The fast
  MD5 hasher in ``test.py`` is a test-only trade-off and must never reach
  production settings.

In ``local.py`` ``DEBUG`` is ``True`` and hosts are restricted to
localhost addresses, but Django's debug pages and toolbar are development
tools: never deploy ``config.settings.local``.

Generation options that affect this feature
-------------------------------------------

``domain_name``
    Becomes the production ``ALLOWED_HOSTS`` default and the fallback
    sender domain for email.

``use_sentry``
    Sends errors to Sentry with user info and HTTP bodies excluded by
    default; see :ref:`sentry`.

``cloud_provider`` and ``use_whitenoise``
    Change where static files are served from, which affects cache and
    access settings but not the HTTPS/HSTS defaults. See
    :ref:`cloud-storage` and :ref:`whitenoise`.

``username_type``
    Chooses username- or email-based accounts. It does not loosen the
    password validators either way. See
    :ref:`Custom User and django-allauth <custom-user-allauth>`.

Things to check before going live
---------------------------------

#. The site is reachable over HTTPS and HTTP redirects to it.
#. ``DJANGO_SECRET_KEY``, ``DJANGO_ADMIN_URL`` and the database and mail
   credentials are set in the environment, never committed.
#. You have a plan for raising ``SECURE_HSTS_SECONDS`` after launch.
#. ``python manage.py check --deploy`` passes; the deployment guides run
   it for you.

See also
--------

- :ref:`settings` for the environment variable to setting mapping.
- :doc:`Troubleshooting </5-help/troubleshooting>` if sign-up fails because the
  mail backend is not configured (mandatory verification needs working
  email; see :ref:`email`).
