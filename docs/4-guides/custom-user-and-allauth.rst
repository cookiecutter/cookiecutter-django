.. _custom-user-allauth:

Custom User and django-allauth
==============================

.. index:: user model, allauth, authentication, registration

What users should know
----------------------

Every generated project ships with a custom user model and a complete
registration, login and account-management flow from django-allauth,
including email verification and optional social login. Start from this
model rather than swapping ``AUTH_USER_MODEL`` later: changing the user
model after the first migration is one of the most painful operations in
Django, and the template does that decision for you up front.

Default configuration
---------------------

The user model lives in ``<project_slug>/users/models.py``. It extends
``AbstractUser``, removes ``first_name`` and adds a single free-form
``name`` field, so nothing assumes a particular name format.

Depending on the ``username_type`` prompt (see below) it is either a
username model or an email-only model. In the email variant ``username``
is removed, ``email`` is unique, ``USERNAME_FIELD`` is ``"email"``, and a
custom ``UserManager`` in ``users/managers.py`` creates users by email.
The detail URL follows the choice: ``users/<username>/`` for usernames,
``users/<pk>/`` for email.

In ``config/settings/base.py``:

- ``AUTH_USER_MODEL = "users.User"``, with Django's own backend and
  allauth's authentication backend both enabled.
- ``ACCOUNT_LOGIN_METHODS`` is the set containing your ``username_type``.
- ``ACCOUNT_EMAIL_VERIFICATION`` is ``"mandatory"``: new users must
  verify their email before they can log in. That makes a working mail
  configuration a hard requirement, not a nice-to-have; see :ref:`email`.
- ``ACCOUNT_ALLOW_REGISTRATION`` reads the
  ``DJANGO_ACCOUNT_ALLOW_REGISTRATION`` environment variable (default
  ``True``), so you can close sign-ups through the environment without
  disabling login or account management.
- ``LOGIN_REDIRECT_URL`` is ``users:redirect`` and ``LOGIN_URL`` is
  ``account_login``.
- ``DJANGO_ADMIN_FORCE_ALLAUTH`` (default ``False``) can force the admin
  login through the allauth workflow.

URL routing is in the generated ``config/urls.py``: ``accounts/`` includes
allauth's URLs, and ``users/`` includes ``users/urls.py`` with the
``redirect``, ``update`` and ``detail`` views. The shipped tests for the
``users`` app (models, forms, views, URLs, admin, tasks and API) are part
of the starting test coverage described in :ref:`testing`.

Where to customise
------------------

- ``users/adapters.py``: ``AccountAdapter`` and ``SocialAccountAdapter``
  currently only gate registration on ``ACCOUNT_ALLOW_REGISTRATION``;
  override methods here for redirects or extra behaviour.
- ``users/forms.py``: ``UserSignupForm`` and ``UserSocialSignupForm`` are
  the signup forms wired in settings; add fields here when you add them
  to the model.
- ``users/models.py``: add your profile fields on ``User`` from day one,
  then run migrations.

Generation options that affect this feature
-------------------------------------------

``username_type``
    ``username`` (default) keeps the username field and requires email
    plus username at signup. ``email`` removes the username everywhere:
    signup asks only for email and password, login uses the email
    address, and detail URLs use the primary key.

``mail_service`` and ``mail_catcher``
    Do not change the user model, but they decide whether verification
    email is delivered by a provider in production or captured locally
    in development. See :ref:`email`.

``domain_name``
    Written into the initial ``sites.Site`` migration, so password-reset
    and verification links use your domain instead of ``example.com``.

``rest_api``
    Adds token/session API endpoints for the same user model under
    ``/api/users/``; see :ref:`rest-api`.

See also
--------

- :ref:`settings` for the allauth-related environment variables.
- The django-allauth documentation linked from that page for adapter and
  form hooks beyond what the template uses.
