.. _rest-api:

REST API Frameworks: DRF or Django Ninja
========================================

.. index:: REST API, Django REST framework, Django Ninja, OpenAPI

Overview
--------

The ``rest_api`` option adds a JSON API to the generated project. ``None`` (default) generates no API. ``DRF`` configures Django REST Framework; ``Django Ninja`` configures Django Ninja. Both include starter user endpoints backed by your custom user model (see :ref:`custom-user-allauth`), restricted to the authenticated user, along with generated OpenAPI docs.

Default configuration
---------------------

Django REST Framework (``rest_api = DRF``)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

- Adds ``rest_framework``, ``rest_framework.authtoken``, ``corsheaders``, and ``drf_spectacular`` to ``INSTALLED_APPS``, and enables the CORS middleware.
- ``config/api_router.py`` registers ``UserViewSet`` at ``/api/users/`` with retrieve, list, update, and ``/me/`` actions. The lookup field follows ``username_type`` (username or primary key).
- ``config/settings/base.py`` requires authentication by default (session or token auth with ``IsAuthenticated``) and configures ``drf-spectacular`` to serve the OpenAPI schema at ``/api/schema/`` and Swagger UI at ``/api/docs/``. In production, the ``SPECTACULAR`` settings restrict both to admin users and set your ``domain_name`` as the server URL.
- Token authentication is exposed at ``/api/auth-token/``.
- ``CORS_URLS_REGEX`` scopes CORS to ``^/api/.*$``; update it if another frontend origin needs access.

Django Ninja (``rest_api = Django Ninja``)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

- Adds ``corsheaders`` to ``INSTALLED_APPS`` and enables the CORS middleware. Token auth is not installed by default.
- ``config/api.py`` creates a ``NinjaAPI`` with session authentication and staff-only access to the interactive docs. ``<project_slug>/users/api/views.py`` defines list, detail, and ``/me/`` GET/PATCH endpoints using Pydantic schemas in ``users/api/schema.py``.
- ``config/urls.py`` mounts the API at ``/api/`` via ``api.urls``.

Generation options
------------------

``rest_api``
    ``None``, ``DRF``, or ``Django Ninja``. The two frameworks are mutually exclusive; switching after generation requires replacing the generated ``config/api*.py`` files.

``username_type``
    Sets the DRF viewset lookup field and the Ninja user detail route parameter.

``use_async``
    Changes the ASGI server only; API configuration stays the same. See :ref:`websocket`.

``domain_name``
    Sets the production OpenAPI server URL for DRF.

See also
--------

- :ref:`settings` for CORS and DRF defaults.
- :ref:`Custom User and django-allauth <custom-user-allauth>` for the underlying user model.
- The `Django REST Framework documentation <https://www.django-rest-framework.org>`_ and `Django Ninja documentation <https://django-ninja.dev>`_.
