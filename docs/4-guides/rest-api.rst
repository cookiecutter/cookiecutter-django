.. _rest-api:

REST API Frameworks: DRF and Django Ninja
=========================================

.. index:: REST API, Django REST framework, Django Ninja, OpenAPI

What users should know
----------------------

The ``rest_api`` prompt adds a JSON API to the generated project. The
default ``None`` generates no API at all. ``DRF`` adds Django REST
Framework; ``Django Ninja`` adds Django Ninja. Both ship with the same
starting point: a users endpoint backed by your custom user model (see
:ref:`custom-user-allauth`), restricted to the requesting user, plus
generated API documentation. Everything else is yours to build.

Default configuration
---------------------

Django REST Framework (``rest_api = DRF``):

- ``rest_framework``, ``rest_framework.authtoken``, ``corsheaders`` and
  ``drf_spectacular`` are added to ``INSTALLED_APPS``, and the CORS
  middleware is enabled.
- ``config/api_router.py`` registers a ``UserViewSet`` exposed at
  ``/api/users/`` with retrieve, list and update operations and a
  ``/me/`` action for the current user. The lookup field follows
  ``username_type`` (username or primary key).
- ``config/settings/base.py`` requires authentication by default
  (session or token auth, ``IsAuthenticated`` permission) and generates
  an OpenAPI schema through drf-spectacular. The schema is served at
  ``/api/schema/`` and Swagger UI at ``/api/docs/``; in production the
  SPECTACULAR settings restrict both to admin users and point at your
  ``domain_name`` as the server URL.
- Token login is available at ``/api/auth-token/``.
- CORS is scoped to ``^/api/.*$`` by ``CORS_URLS_REGEX``; widen it
  deliberately if a separate frontend origin needs access.

Django Ninja (``rest_api = Django Ninja``):

- Only ``corsheaders`` is added to ``INSTALLED_APPS`` (plus the CORS
  middleware). There is no token auth application.
- ``config/api.py`` builds a ``NinjaAPI`` with session authentication
  and staff-only access to the interactive docs. The out-of-the-box
  router in ``<project_slug>/users/api/views.py`` serves list, detail,
  ``/me/`` GET and PATCH endpoints with Pydantic schemas from
  ``users/api/schema.py``.
- ``config/urls.py`` mounts the API at ``/api/`` via ``api.urls``.

Generation options that affect this feature
-------------------------------------------

``rest_api``
    ``None``, ``DRF`` or ``Django Ninja``. The two frameworks are
    mutually exclusive in the template: switching after generation means
    replacing the generated ``config/api*.py`` wiring yourself.

``username_type``
    Determines the user lookup used by the DRF viewset and which Ninja
    detail route is generated.

``use_async``
    Only affects the ASGI server the API runs on; neither framework
    config above changes. See :ref:`websocket`.

``domain_name``
    Used in the production OpenAPI server URL for DRF.

See also
--------

- :ref:`settings` for the CORS and DRF-related defaults.
- :ref:`Custom User and django-allauth <custom-user-allauth>` for the
  model behind the endpoints.
- The `Django REST Framework documentation <https://www.django-rest-framework.org>`_
  and the `Django Ninja documentation <https://django-ninja.dev>`_ for
  everything beyond the generated starter endpoints.
