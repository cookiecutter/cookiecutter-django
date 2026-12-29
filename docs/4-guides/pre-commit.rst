.. _pre-commit:

Code Quality Hooks with pre-commit
==================================

.. index:: pre-commit, code quality, hooks

Overview
--------

Every generated project includes a ``.pre-commit-config.yaml`` configured with Ruff (Python linting and formatting), djLint (Django templates), Prettier (other web and config files), ``django-upgrade``, and standard checks from ``pre-commit-hooks`` (trailing whitespace, merge-conflict markers, and private keys).

Once installed, hooks run automatically on ``git commit``, and can also be invoked manually with ``pre-commit run``.

Default configuration
---------------------

The generated ``.pre-commit-config.yaml`` skips ``docs/``, migrations, and ``devcontainer.json``, and targets pre-commit 3.2.0 or newer on Python 3.14.

After generating a project and initializing git, install the hooks once per clone::

    uv run pre-commit install

To run all hooks across the entire repository::

    uv run pre-commit run --all-files

The config enables weekly ``pre-commit.ci`` autoupdates. Linting and formatting rules live in ``pyproject.toml`` (``[tool.ruff]`` and ``[tool.djlint]``); edit those sections to customize checks. See :doc:`Linters </4-guides/linters>` for Ruff details.

Generation options
------------------

All generated projects include ``.pre-commit-config.yaml``. Related options:

``windows``
    Keeps hooks compatible with Windows environments; no option disables pre-commit.

``editor``
    Adds PyCharm or VS Code config files alongside pre-commit; hooks run from the terminal regardless of editor.

``use_docker``
    Hooks run on the host rather than inside containers. Install pre-commit locally even when developing with Docker.

See also
--------

- :doc:`Linters </4-guides/linters>` for running Ruff and djLint directly.
- :doc:`/2-local-development/developing-locally` for the initial setup order (``uv sync``, ``git init``, then ``pre-commit install``).
- The `pre-commit documentation <https://pre-commit.com>`_ for adding custom hooks.
