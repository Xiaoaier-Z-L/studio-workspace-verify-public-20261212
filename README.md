# Studio workspace validation fixture

Minimal Agent Server App generated with AgentKit CLI and reviewed for Studio high-code workspaces. Public and private validation repositories contain the same files. No credentials are included.

## Import and debug

Import the repository, open the project, select Debug, and reload saved code. Send a greeting; the expected response is `STUDIO_WORKSPACE_OK`. Model credentials come from the configured Studio workspace tool. Do not commit credentials.

## Configuration paths

`agentkit.yaml` must be in the current project root. `common.entry_point` and `common.dependencies_file` are relative to that root. This repository uses `agent.py` and `requirements.txt` alongside the YAML.

If a ZIP retains an outer directory called `hello_world`, either import a ZIP whose files are already at the root, or place a root YAML with `entry_point: hello_world/agent.py` and `dependencies_file: hello_world/requirements.txt`. Copying only YAML does not copy the referenced code or dependencies. Save all files, then reload saved code.

Studio distinguishes missing configuration, missing referenced files, and invalid configuration. Correct the reported setting and reload. A dependency/model/service failure is a separate problem; include its request ID when asking an administrator.

## Run outside Studio

Use Python 3.12, install requirements, configure your model through environment variables, and run `python agent.py`. The service listens on `0.0.0.0:${PORT:-8000}`. The dependencies match the E97 sandbox used in this validation; retain your deployment's supported versions when adapting it.
