.. _anyoauth:

AnyOAuth social login
======================

Projects generated with ``use_anyoauth=y`` can sign users in with `AnyOAuth`_ using
django-allauth's built-in OpenID Connect provider. AnyOAuth brokers Google, GitHub and
passwordless email and returns a project-scoped OpenID Connect profile; the generated
project keeps its own session and user table.

Configuration
-------------

Create an AnyOAuth project, add the callback URL for your generated project, and copy the
project's client ID and secret.

The callback URL is the allauth OpenID Connect callback with the ``anyoauth`` provider ID:

* Local development: ``http://localhost:8000/accounts/oidc/anyoauth/login/callback/``
* Production: ``https://<your-domain>/accounts/oidc/anyoauth/login/callback/``

Set the credentials in your environment or in the matching ``.envs`` file:

* ``ANYOAUTH_CLIENT_ID`` — the AnyOAuth project client ID.
* ``ANYOAUTH_CLIENT_SECRET`` — the AnyOAuth project client secret.
* ``ANYOAUTH_OIDC_DISCOVERY_URL`` — optional discovery URL. It defaults to
  ``https://api.anyoauth.com/.well-known/openid-configuration``. For a project-scoped
  issuer use ``https://api.anyoauth.com/p/<project_id>/.well-known/openid-configuration``.

The generated settings register the ``anyoauth`` OpenID Connect app with PKCE (S256)
enabled and map the verified ``email``, ``name`` and ``preferred_username`` claims through
the project's existing ``SocialAccountAdapter``.

Usage
-----

* The login page lists **AnyOAuth** with the other allauth providers.
* Start the flow directly at ``/accounts/oidc/anyoauth/login/``.
* AnyOAuth uses the project's default upstream provider. To choose one for a single
  request, pass allauth's ``auth_params`` parameter, for example
  ``/accounts/oidc/anyoauth/login/?auth_params=provider%3Dgithub``.

.. _AnyOAuth: https://anyoauth.com
