.. _security:

Security Defaults
=================

.. index:: security, HTTPS, HSTS, SSL, passwords

Overview
--------

Production settings in ``config/settings/production.py`` enable HTTPS, HSTS, and secure cookies by default, while ``config/settings/local.py`` relaxes them for local development. In production, supply the required environment variables and terminate HTTPS in front of Django.

Default configuration
---------------------

In ``production.py``:

- ``DJANGO_SECRET_KEY`` and ``DJANGO_ADMIN_URL`` have no defaults, so startup fails if either is unset. Use a long random secret and a non-obvious admin URL path. See :ref:`settings` for every required variable.
- ``DJANGO_ALLOWED_HOSTS`` defaults to your ``domain_name``.
- ``SECURE_PROXY_SSL_HEADER`` assumes HTTPS is terminated in front of Django (by Traefik, nginx, a load balancer, or the hosting platform), and ``SECURE_SSL_REDIRECT`` defaults to ``True``.
- Session and CSRF cookies are marked ``Secure`` and use the ``__Secure-`` name prefix.
- ``SECURE_HSTS_INCLUDE_SUBDOMAINS`` and ``SECURE_HSTS_PRELOAD`` default to ``True``. ``SECURE_HSTS_SECONDS`` starts at 60 seconds with a comment reminding you to raise it (for example to ``518400``) once you confirm HTTPS works as expected.
- ``SECURE_CONTENT_TYPE_NOSNIFF`` defaults to ``True``.

In ``base.py`` (all environments):

- ``SESSION_COOKIE_HTTPONLY`` and ``CSRF_COOKIE_HTTPONLY`` are ``True``, and ``X_FRAME_OPTIONS`` is ``DENY``.
- ``PASSWORD_HASHERS`` puts Argon2 first, with PBKDF2 and BCrypt fallbacks, and Django's standard password validators (similarity, minimum length, common passwords, numeric-only) are enabled. ``test.py`` swaps in MD5 for test speed only.

In ``local.py``, ``DEBUG`` is ``True`` and ``ALLOWED_HOSTS`` is restricted to localhost. Never deploy with ``config.settings.local``.

Generation options
------------------

``domain_name``
    Sets the default production ``ALLOWED_HOSTS`` entry and the default email sender domain.

``use_sentry``
    Sends errors to Sentry with user details and HTTP request bodies excluded by default. See :ref:`sentry`.

``cloud_provider`` and ``use_whitenoise``
    Control where static files are served from without changing the HTTPS or HSTS settings. See :ref:`cloud-storage` and :ref:`whitenoise`.

``username_type``
    Chooses username- or email-based login; password validators stay the same either way. See :ref:`Custom User and django-allauth <custom-user-allauth>`.

Pre-launch checklist
--------------------

#. Verify the site is reachable over HTTPS and HTTP redirects to HTTPS.
#. Set ``DJANGO_SECRET_KEY``, ``DJANGO_ADMIN_URL``, and database and email credentials via environment variables rather than committing them.
#. Raise ``SECURE_HSTS_SECONDS`` after verifying HTTPS in production.
#. Confirm ``python manage.py check --deploy`` passes.

See also
--------

- :ref:`settings` for the environment variable mapping.
- :doc:`Troubleshooting </5-help/troubleshooting>` if sign-up fails due to an unconfigured mail backend (see :ref:`email`).
