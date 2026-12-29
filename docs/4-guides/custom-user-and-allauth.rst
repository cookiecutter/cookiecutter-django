.. _custom-user-allauth:

Custom User and django-allauth
==============================

.. index:: user model, allauth, authentication, registration

Overview
--------

Every generated project includes a custom user model and registration, login, email verification, and optional social login powered by ``django-allauth``. Because changing ``AUTH_USER_MODEL`` after initial migrations is difficult in Django, the template sets up ``users.User`` from the start.

Default configuration
---------------------

The user model in ``<project_slug>/users/models.py`` subclasses ``AbstractUser``, removes ``first_name`` and ``last_name``, and adds a single ``name`` field.

Depending on ``username_type``, the model uses either usernames or email addresses for login. In the ``email`` variant, ``username`` is removed, ``email`` is unique, ``USERNAME_FIELD`` is ``"email"``, and ``UserManager`` in ``users/managers.py`` creates users by email. The user detail URL is ``users/<username>/`` for username accounts and ``users/<pk>/`` for email accounts.

In ``config/settings/base.py``:

- ``AUTH_USER_MODEL = "users.User"``, with both Django's ``ModelBackend`` and allauth's authentication backend enabled.
- ``ACCOUNT_LOGIN_METHODS`` matches your ``username_type`` choice.
- ``ACCOUNT_EMAIL_VERIFICATION`` is ``"mandatory"``, so users must verify their email before logging in. A working email backend is required for registration to succeed; see :ref:`email`.
- ``ACCOUNT_ALLOW_REGISTRATION`` reads ``DJANGO_ACCOUNT_ALLOW_REGISTRATION`` (default ``True``), letting you disable new sign-ups via environment variable while keeping login and account management working.
- ``LOGIN_REDIRECT_URL`` is ``users:redirect`` and ``LOGIN_URL`` is ``account_login``.
- ``DJANGO_ADMIN_FORCE_ALLAUTH`` (default ``False``) can route Django admin logins through allauth.

In ``config/urls.py``, ``accounts/`` includes allauth's URLs and ``users/`` includes ``users/urls.py`` (``redirect``, ``update``, and ``detail`` views). Starter tests for the ``users`` app are included; see :ref:`testing`.

Where to customize
------------------

- ``users/adapters.py``: ``AccountAdapter`` and ``SocialAccountAdapter`` enforce ``ACCOUNT_ALLOW_REGISTRATION``. Override methods here for custom redirects or signup logic.
- ``users/forms.py``: ``UserSignupForm`` and ``UserSocialSignupForm`` are wired in settings; add fields here when extending the signup flow.
- ``users/models.py``: add profile fields to ``User`` and generate migrations.

Generation options
------------------

``username_type``
    ``username`` (default) keeps the username field and requires both email and username on signup. ``email`` removes usernames, logs in by email, and uses primary keys in user detail URLs.

``mail_service`` and ``mail_catcher``
    Control how verification email is delivered in production or captured in local development. See :ref:`email`.

``domain_name``
    Populates the initial ``sites.Site`` migration so password-reset and verification links use your domain instead of ``example.com``.

``rest_api``
    Adds user API endpoints under ``/api/users/``. See :ref:`rest-api`.

See also
--------

- :ref:`settings` for allauth environment variables.
- The `django-allauth documentation <https://docs.allauth.org>`_ for adapter and form hooks.
