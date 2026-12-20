.. _websocket:

=========
Websocket
=========

You can enable web sockets if you select ``use_async`` option when creating a project. That indicates whether the project can use web sockets with Uvicorn + Gunicorn.

What users should know
----------------------

The generated websocket support is a minimal working example, not a
framework: it accepts a connection, answers the text ``ping`` with
``pong!`` and closes on disconnect. Use it to verify the ASGI plumbing
end to end, then replace ``websocket_application`` with your own scope
handling (for example a Channels consumer or a framework of your
choice). Ordinary HTTP requests are unaffected: they are served by
Django as usual. See :ref:`project-stack` for how this fits the rest of
the generated stack.

Default configuration
---------------------

When ``use_async`` is ``y``:

- ``config/asgi.py`` exposes ``application``, which dispatches on scope
  type: ``http`` goes to Django's ASGI application, ``websocket`` goes
  to ``config/websocket.py``, and anything else raises
  ``NotImplementedError``.
- ``config/websocket.py`` contains the example receive loop described
  above.
- Local development runs Uvicorn against ``config.asgi:application``
  (with reload under Docker), instead of the WSGI development server.
  The production Docker image runs Gunicorn with the Uvicorn worker
  against ``config.asgi``.
- In ``config/urls.py``, static files are additionally served through
  ``staticfiles_urlpatterns()`` in DEBUG, because the ASGI development
  setup does not use the WSGI static handling.

Generation options that affect this feature
-------------------------------------------

``use_async``
    The master switch. With ``n``, no ASGI dispatch or websocket example
    is generated and the project runs on WSGI/Gunicorn only.

``use_docker``
    Changes the server commands (Compose ``start`` scripts pick Uvicorn
    locally and Gunicorn plus UvicornWorker in production) but not the
    ``config.asgi`` entry point.

``frontend_pipeline``
    Does not change websocket handling; Gulp/Webpack live reload is a
    separate mechanism from websockets. See :ref:`frontend-pipeline`.

Usage
-----

JavaScript example: ::

    > ws = new WebSocket('ws://localhost:8000/') // or 'wss://<mydomain.com>/' in prod
    WebSocket {url: "ws://localhost:8000/", readyState: 0, bufferedAmount: 0, onopen: null, onerror: null, …}
    > ws.onmessage = event => console.log(event.data)
    event => console.log(event.data)
    > ws.send("ping")
    undefined
    pong!


If you don't use Traefik, you might have to configure your reverse proxy accordingly (example with Nginx_). In production the socket is
``wss://`` behind the same HTTPS termination described in
:ref:`security`; the Docker deployment guide covers the Traefik setup.

.. _Nginx: https://www.nginx.com/blog/websocket-nginx/
