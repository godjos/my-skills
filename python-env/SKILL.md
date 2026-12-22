---
name: python-env
description: Locate and verify an existing Python interpreter for a project on Windows or Linux when the environment is unclear, Python is missing, or dependencies resolve in the wrong environment. Covers Conda, Mamba, venv, uv, Poetry and batch jobs.
---

# Select a project Python interpreter

Skip discovery when the requested interpreter is already verified for this task. Work on the machine and in the execution context that will run the code. A Windows client, a Linux login shell and a batch job can have different environments.

## Find the intended environment

1. Follow explicit user and project instructions. Check relevant launch scripts, job files, README and environment declarations for an interpreter path, environment name and Python version. Inspect only the needed fields. Avoid dumping environment variables or secrets.
2. Check existing candidates in project context. A named Conda environment in an environment file, a project-local virtual environment and a lockfile give different clues. A lockfile alone does not establish that anything is installed. Prefer the project-specific match over an unrelated active shell or Conda base.
3. If several candidates remain, compare their actual Python versions and required package versions. Ask only when the remaining choice would change results. If an explicitly required environment is missing, report the gap before running the workload.

## Discover existing interpreters

Use only the checks needed. Stop when a suitable interpreter is verified.

- **Windows PowerShell** — look for `.venv\Scripts\python.exe` and `venv\Scripts\python.exe`. Use `Get-Command python,python3,py,conda,mamba,micromamba,uv,poetry -All -ErrorAction SilentlyContinue`. If available, `py -0p` lists registered installations. A WindowsApps alias alone does not prove Python is installed. Avoid launching store placeholders.
- **Linux** — check `.venv/bin/python`, `venv/bin/python` and `command -v python3 python conda mamba micromamba uv poetry`. On clusters, inspect the project's module setup and the actual job environment. Do not change global shell startup files.
- **Conda and Mamba** — check the current virtual environment or Conda prefix and any project-specified location. If the manager is missing from PATH, look under common user installations of Miniconda, Miniforge and Anaconda, including `Scripts/conda.exe` or `bin/conda`. Use the available manager's `env list` to find a matching prefix. Prefer `conda run -p "<prefix>" python ...` or the corresponding Mamba command when activation matters. A fixed interpreter path is sufficient for an ordinary venv.
- **uv and Poetry** — check the existing project venv first. For uv, use `uv --offline --no-cache python find --no-python-downloads` to locate an installed candidate without relying on a writable shared cache. Verify its project match. For Poetry, use `poetry env info --executable`. Avoid commands that implicitly create, download or synchronize an environment during discovery.

## Verify before use

Use a trusted interpreter. In PowerShell prefix a quoted executable path with `&`. For a Conda run command, apply the same launcher to the probe and workload.

```sh
"<python>" -B -c "import sys; print(sys.executable); print(sys.version.split()[0]); print(sys.prefix)"
```

Compare the path, prefix and version with project requirements. If needed, query a required distribution with `importlib.metadata.version('distribution-name')` using the same interpreter. Distinguish an absent package from an interpreter mismatch. Honor required activation scripts and runtime libraries in the same shell or job step.

Use that interpreter consistently for scripts, tests and package checks. Report the interpreter and version when they affect reproducibility. Discovery alone does not authorize installations, environment changes or edits to project files.
