.. _websocket:

=========
Websocket
=========

You can enable WebSocket support by selecting the ``use_async`` option when generating a project, which runs the project on ASGI with Uvicorn and Gunicorn.

Overview
--------

The generated WebSocket handler is a minimal working example: it accepts a connection, replies to ``ping`` with ``pong!``, and closes on disconnect. Use it to verify ASGI routing end to end, then replace ``websocket_application`` with your own ASGI handler (such as Django Channels). Regular HTTP requests continue to be served by Django as usual. See :ref:`project-stack` for how this fits with the rest of the stack.

Default configuration
---------------------

When ``use_async`` is ``y``:

- ``config/asgi.py`` exposes ``application`` and dispatches by scope type: ``http`` goes to Django's ASGI application, ``websocket`` goes to ``config/websocket.py``, and other scope types raise ``NotImplementedError``.
- ``config/websocket.py`` implements the ``ping``/``pong!`` receive loop.
- Local development runs Uvicorn against ``config.asgi:application`` (with reload under Docker) instead of the WSGI server. Production Docker uses Gunicorn with ``UvicornWorker``.
- ``config/urls.py`` appends ``staticfiles_urlpatterns()`` in ``DEBUG`` mode because ASGI development does not use WSGI static-file handling.

Generation options
------------------

``use_async``
    Enables or disables ASGI and the WebSocket example. With ``n``, the project runs on WSGI/Gunicorn only.

``use_docker``
    Updates Compose start scripts to run Uvicorn locally and Gunicorn with ``UvicornWorker`` in production; ``config.asgi`` stays the same.

``frontend_pipeline``
    Independent of WebSocket handling; Gulp and Webpack live reload run separately. See :ref:`frontend-pipeline`.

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


If you do not use Traefik, configure your reverse proxy for WebSockets (for example with Nginx_). In production, connections use ``wss://`` behind the HTTPS termination described in :ref:`security`; the Docker deployment guide covers Traefik.

.. _Nginx: https://www.nginx.com/blog/websocket-nginx/
