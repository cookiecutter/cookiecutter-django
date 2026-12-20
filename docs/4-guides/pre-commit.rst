.. _pre-commit:

Code Quality Hooks with pre-commit
==================================

.. index:: pre-commit, code quality, hooks

What users should know
----------------------

Every generated project includes a ``.pre-commit-config.yaml`` so common
problems are caught before code review instead of during it. The hooks
cover formatting and linting (Ruff for Python, djLint for templates,
Prettier for other file types), ``django-upgrade`` for staying current
with the Django version, and basic hygiene checks from pre-commit-hooks
such as trailing whitespace, merge conflicts and private keys.

Hooks run on commit once installed, but they are also just commands:
anything a hook does can be run by hand with ``pre-commit run``.

Default configuration
---------------------

The generated ``.pre-commit-config.yaml`` runs hooks on every commit,
skips ``docs/``, migrations and ``devcontainer.json``, and requires
pre-commit 3.2.0 or newer with Python 3.14.

After generating a project and initialising git, install the hooks once
per clone::

    uv run pre-commit install

Then run all hooks against the whole project at any time with::

    uv run pre-commit run --all-files

The configuration also enables pre-commit's own CI autoupdate (weekly),
which keeps hook versions current through pull requests. Linting rules
and style configuration live in ``pyproject.toml`` (``[tool.ruff]`` and
``[tool.djlint]``), not in the pre-commit file: edit them there. Ruff
configuration details are covered in :doc:`Linters </4-guides/linters>`.

Generation options that affect this feature
-------------------------------------------

None of the generation prompts remove the pre-commit configuration. A
few options change which tools the project receives and therefore what
the hooks can check:

``windows``
    The generated hooks assume Windows-compatible invocation; no option
    disables them.

``editor``
    PyCharm and VS Code projects get matching editor configuration, but
    pre-commit itself is editor-independent and runs from the terminal.

``use_docker``
    Hooks run on the host, not inside containers. The Docker guides
    mention installing pre-commit locally for this reason.

If your team keeps local environments in version control
(``keep_local_envs_in_vcs``), generated ``.envs`` files are inputs to the
project rather than secrets to exclude, which is separate from what the
hooks check.

See also
--------

- :doc:`Linters </4-guides/linters>` for what Ruff and djLint check and how to run them
  directly.
- :doc:`/2-local-development/developing-locally` for the setup order
  (``uv sync``, ``git init``, then ``pre-commit install``).
- The `pre-commit documentation <https://pre-commit.com>`_ for writing
  project-specific hooks.
