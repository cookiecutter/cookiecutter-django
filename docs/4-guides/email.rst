.. _email:

Email: Anymail in Production, Catchers Locally
==============================================

.. index:: email, Anymail, Mailgun, Mailpit, Mailtrap

What users should know
----------------------

Email is configured differently in each environment on purpose.

In production, Django sends mail through django-anymail, which talks to
a transactional provider's API instead of a raw SMTP server. The provider
is chosen at generation time and its credentials are read from the
environment. In local development nothing leaves your machine: mail goes
to the console, or to a local catcher that shows messages in a web UI.

This split matters because account registration depends on it.
django-allauth is generated with mandatory email verification (see
:ref:`custom-user-allauth`), so if the production mail backend has no
valid credentials, sign-up breaks with a server error. The
``Troubleshooting`` page walks through that symptom.

Default configuration
---------------------

Production (``config/settings/production.py``):

- ``anymail`` is added to ``INSTALLED_APPS`` and ``EMAIL_BACKEND`` points
  at the backend for your ``mail_service`` choice: Mailgun by default,
  Amazon SES if selected (the combination the README suggests when AWS
  is the cloud provider), or
  Mailjet, Mandrill, Postmark, Sendgrid, Brevo, SparkPost, or plain SMTP
  for ``Other SMTP``.
- Each Anymail ``ANYMAIL`` setting reads its API key (and sender domain
  or API URL where the provider needs one) from the environment with no
  fallback. The :ref:`settings` table lists them all, for example
  ``MAILGUN_API_KEY`` and ``MAILGUN_DOMAIN`` for Mailgun.
- ``DEFAULT_FROM_EMAIL`` defaults to
  ``"<project_name> <noreply@<domain_name>>"`` and can be overridden with
  ``DJANGO_DEFAULT_FROM_EMAIL``; ``SERVER_EMAIL`` and
  ``DJANGO_EMAIL_SUBJECT_PREFIX`` follow the same pattern.

Local (``config/settings/local.py``):

- With no mail catcher, ``EMAIL_BACKEND`` is the console backend, so
  messages are printed to the terminal where ``runserver`` is running.
- With ``mail_catcher`` set to Mailpit, mail is sent to SMTP
  ``localhost:1025`` bare-metal, or to the ``mailpit`` Compose service
  under Docker, and readable at ``http://localhost:8025``.
- With ``mail_catcher`` set to Mailtrap Local, the same applies on port
  3535 (service name ``mailtrap-local`` under Docker).

The step-by-step mail catcher setup for both bare-metal and Docker
development is documented in the local development guides; this page is
the map of which setting produces which behaviour.

Tests
    ``config/settings/test.py`` uses the in-memory locmem backend, so
    tests can assert on outgoing mail without any server.

Generation options that affect this feature
-------------------------------------------

``mail_service``
    Selects the production Anymail backend and the environment variables
    you must provide. Switching providers later means editing the Anymail
    block in ``production.py`` and the variables in your environment;
    the rest of the project does not care.

``mail_catcher``
    ``None``, ``Mailpit`` or ``Mailtrap Local``. Only affects
    ``config/settings/local.py`` (and the Docker service if
    ``use_docker`` is ``y``).

``use_docker``
    Changes the local SMTP host from ``localhost`` to the Compose
    service name, and runs the catcher in a container.

``cloud_provider``
    Does not configure email by itself. Note the README summary: Amazon
    SES is suggested when AWS is the selected cloud provider, but
    ``mail_service`` is an independent prompt and any combination works.

``domain_name`` and ``project_name``
    Provide the default from-address and subject prefix shown above.

See also
--------

- :ref:`settings` for the complete environment variable table.
- :doc:`/2-local-development/developing-locally` for installing and
  running Mailpit or Mailtrap Local without Docker.
- :doc:`/2-local-development/developing-locally-docker` for the same
  under Docker.
- The `django-anymail documentation <https://anymail.readthedocs.io>`_
  for provider-specific options such as tags and webhooks.
