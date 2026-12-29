.. _email:

Email: Anymail in Production, Catchers Locally
==============================================

.. index:: email, Anymail, Mailgun, Mailpit, Mailtrap

Overview
--------

Production uses ``django-anymail`` to send transactional email through a provider API configured via environment variables. Local development never sends external email: messages go to the console or a local mail catcher web UI.

Because ``django-allauth`` defaults to mandatory email verification (see :ref:`custom-user-allauth`), missing or invalid production mail credentials cause sign-up to fail with a server error. See :doc:`Troubleshooting </5-help/troubleshooting>` for diagnosing that error.

Default configuration
---------------------

Production (``config/settings/production.py``):

- ``anymail`` is added to ``INSTALLED_APPS`` and ``EMAIL_BACKEND`` matches your ``mail_service`` choice: Mailgun (default), Amazon SES, Mailjet, Mandrill, Postmark, Sendgrid, Brevo, SparkPost, or standard SMTP (``Other SMTP``).
- Each ``ANYMAIL`` setting reads its API key (and domain or API URL where required) from the environment with no fallback. See :ref:`settings` for the variable names (for example, ``MAILGUN_API_KEY`` and ``MAILGUN_DOMAIN``).
- ``DEFAULT_FROM_EMAIL`` defaults to ``"<project_name> <noreply@<domain_name>>"`` and can be overridden with ``DJANGO_DEFAULT_FROM_EMAIL``. ``SERVER_EMAIL`` and ``DJANGO_EMAIL_SUBJECT_PREFIX`` follow the same convention.

Local (``config/settings/local.py``):

- With ``mail_catcher`` set to ``None``, ``EMAIL_BACKEND`` uses Django's console backend and prints messages to stdout.
- With ``Mailpit``, email goes to SMTP ``localhost:1025`` (or the ``mailpit`` Compose service under Docker), with the web UI at ``http://localhost:8025``.
- With ``Mailtrap Local``, email goes to port 3535 (or the ``mailtrap-local`` Compose service under Docker).

Tests (``config/settings/test.py``):

- Uses Django's in-memory ``locmem`` backend so tests can inspect outgoing mail without an external server.

Generation options
------------------

``mail_service``
    Selects the production Anymail backend and its required environment variables. To switch providers later, update the ``ANYMAIL`` block in ``production.py`` and the corresponding environment variables.

``mail_catcher``
    ``None``, ``Mailpit``, or ``Mailtrap Local``. Affects ``config/settings/local.py`` and, when ``use_docker`` is ``y``, the local Compose stack.

``use_docker``
    Switches the local SMTP host from ``localhost`` to the Compose service name and runs the mail catcher in a container.

``cloud_provider``
    Independent of email configuration. Amazon SES pairs naturally with AWS, though any ``mail_service`` works with any ``cloud_provider``.

``domain_name`` and ``project_name``
    Populate the default sender address and email subject prefix.

See also
--------

- :ref:`settings` for all email environment variables.
- :doc:`/2-local-development/developing-locally` for setting up Mailpit or Mailtrap Local without Docker.
- :doc:`/2-local-development/developing-locally-docker` for Docker Compose mail catcher usage.
- The `django-anymail documentation <https://anymail.readthedocs.io>`_ for provider-specific options such as tags and webhooks.
