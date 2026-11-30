> [!note] Purpose:
>
> How to install QSlicer as a user, how the web app is hosted and updated, and how a new version reaches PyPI. The commands and every hardening setting are also in the repository's `deploy/README.md` and the README's "Releasing" section, next to the files they describe.

> [!note] Summary:
>
> - **Users install with `pip install qslicer`** (Python 3.10+), or use a hosted web app. Nothing else to set up.
> - **The web app runs as gunicorn behind nginx under a locked-down systemd unit**, one worker with four threads. The campus host is set up exactly as the files in `deploy/` describe.
> - **Updating a host is manual:** `git pull`, then restart the service. There is no automatic deployment.
> - **Releases go through GitHub Actions with PyPI trusted publishing.** Bump `__version__`, run the workflow for TestPyPI, then push a `v` tag for PyPI.

---

### Contents

1. [Installing as a user](#installing-as-a-user)
2. [Hosting the web app](#hosting-the-web-app)
3. [Updating a host](#updating-a-host)
4. [Troubleshooting a host](#troubleshooting-a-host)
5. [Releasing the package](#releasing-the-package)

## Installing as a user

```bash
pip install qslicer               # the package and the `qslicer` command
pip install "qslicer[viz]"        # adds matplotlib for `qslicer viz`
qslicer lint my_circuit.py
```

The package asks for `qiskit>=2.6,<2.7`, so it installs beside other Qiskit 2.6 tools. To run the web app from a checkout instead, see [Run it](Project-Documentation/Developer-Guide#run-it). Using the web app needs only a browser: pick an example or paste a program on the **Slicer** page, press **Analyze**, and click a node. The demo video linked on [Home](Home) walks through it.

## Hosting the web app

```mermaid
flowchart LR
    B["Browser"] --> N["nginx :80<br/>rate limit /api/analyze 30/min<br/>bodies ≤ 2 MB"]
    N --> G["gunicorn 127.0.0.1:8000<br/>1 worker, 4 threads<br/>systemd: DynamicUser,<br/>read-only filesystem, no network"]
    G --> S["Sandboxed child process<br/>per analysis<br/>memory, CPU, time limits"]
    G -.-> C[("Dependence graph cache<br/>24 analyses, in memory")]
```

| File | Goes to | Does |
|---|---|---|
| `deploy/nginx/quantum-slicing.conf` | `/etc/nginx/sites-available/` | Routes the host name to gunicorn, rate-limits analysis, caps body size |
| `deploy/quantum-slicer.service` | `/etc/systemd/system/` | Runs gunicorn as a hardened service |
| `webapp/wsgi.py` | stays in the repository | The WSGI object gunicorn loads |

### The hosts

| Host | Set up from | Notes |
|---|---|---|
| http://quantum-slicing.capstone.csi.miamioh.edu | `deploy/` as it is in the repository | Ubuntu, checkout at `/home/ubuntu/slicing-for-quantum-programs`. Live since 2026-10-01. The host has no stored GitLab credentials, so a `git pull` there asks for them. |
| https://qslicer.calebturner.dev | The same app, kept running by Caleb Turner (turne249@miamioh.edu) | The public-deployment notes below apply. Ask him for access or details. |

### Install on a new Ubuntu host

```bash
cd /home/ubuntu
git clone <repository URL> slicing-for-quantum-programs
cd slicing-for-quantum-programs
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt -r webapp/requirements.txt gunicorn -e .

sudo cp deploy/quantum-slicer.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now quantum-slicer
curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8000/          # expect 200

sudo cp deploy/nginx/quantum-slicing.conf /etc/nginx/sites-available/quantum-slicing
sudo ln -sf /etc/nginx/sites-available/quantum-slicing /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

If the checkout is somewhere else, change `WorkingDirectory`, both paths in `ExecStart`, and `BindReadOnlyPaths` in the service file. If the host name changes, change `server_name` in the nginx file.

### Why it is set up this way

- **Nothing submitted is executed.** Both front ends read the program. What a submission can still cost is CPU and memory while it is parsed, which the parse limits, the sandbox and the unit's `MemoryMax` and `TasksMax` bound.
- **Defence in depth.** The unit runs as a throwaway user (`DynamicUser`), sees a read-only filesystem with only the checkout under `/home`, and cannot open network connections (`IPAddressDeny=any`).
- **One worker, on purpose.** `/api/slice` looks up a token that `/api/analyze` stored in process memory. A second worker would not have it, and users would be told to analyse again at random. To scale, move the cache out of process (Redis, or rebuild the graph per slice); do not raise `--workers`.
- **For a site open to the internet**, keep the sandbox on (`QSLICER_SANDBOX`, the default on Linux) and size `MemoryMax` for the server plus `QSLICER_SANDBOX_JOBS` children. Behind a tunnel or CDN, nginx sees every request from 127.0.0.1, so set `set_real_ip_from 127.0.0.1;` and the proxy's real-IP header, or the rate limit becomes one bucket for everyone.
- **The Benchmark page is off.** It costs far more CPU than an analysis. Uncomment `Environment=QSLICER_BENCHMARK=1` in the unit to serve it.

The variables that tune the app are listed under [Configuration](Project-Documentation/Developer-Guide#configuration).

### Windows

gunicorn does not run on Windows. waitress does, and is single-process, which suits the cache. None of the systemd hardening applies, and the sandbox is not available, so use Windows only for trying it out:

```bash
waitress-serve --listen=127.0.0.1:8000 --threads=4 --call webapp.wsgi:application
```

## Updating a host

```bash
cd /home/ubuntu/slicing-for-quantum-programs
git pull
.venv/bin/pip install -r requirements.txt -r webapp/requirements.txt -e .    # only if requirements changed
sudo systemctl restart quantum-slicer
```

If `deploy/quantum-slicer.service` changed, copy it again and run `sudo systemctl daemon-reload` before the restart. If the nginx file changed, copy it and `sudo nginx -t && sudo systemctl reload nginx`. Restarting empties the analysis cache, so open pages are told to analyse again.

Check the whole path afterwards:

```bash
curl -sS -o /dev/null -w '%{http_code}\n' http://quantum-slicing.capstone.csi.miamioh.edu/
curl -sS http://quantum-slicing.capstone.csi.miamioh.edu/api/examples | head -c 200
```

## Troubleshooting a host

| Symptom | Cause |
|---|---|
| `status=200/CHDIR` | `BindReadOnlyPaths` does not match the checkout path |
| `status=203/EXEC` | gunicorn is not installed in `.venv` |
| `status=226/NAMESPACE` | A path in `BindReadOnlyPaths` does not exist |
| `Permission denied` in the journal | The checkout is not world-readable: `chmod -R o+rX` on it |
| 502 from nginx while the service runs | gunicorn is not on `127.0.0.1:8000` |
| 429 in the nginx log | The analysis rate limit (30 a minute, burst of 10) |

```bash
journalctl -u quantum-slicer -f                         # the app, with tracebacks
sudo tail -f /var/log/nginx/quantum-slicing.error.log   # proxy and rate limiting
```

## Releasing the package

The release workflow is described on [Testing and CI](Project-Documentation/Testing-and-CI#cicd). It runs on the GitHub mirror, so push `main` there before releasing.

### Once

1. On GitHub, under Settings > Environments, add `testpypi` and `pypi`. Give `pypi` a required reviewer if releases should need approval.
2. On [TestPyPI](https://test.pypi.org/manage/account/publishing/) and [PyPI](https://pypi.org/manage/account/publishing/), add a trusted publisher: project `qslicer`, owner `TheLuminec`, repository `qslicer`, workflow `release.yml`, environment `testpypi` or `pypi`. This is already done for the current repository; a new team publishing from its own fork has to add its own, and needs to be made a maintainer of the `qslicer` project on PyPI.

### Each release

1. Set `__version__` in `qslicer/__init__.py`. It is the only copy of the version. Follow semantic versioning: a change to the Python API or the CLI that breaks callers is a minor bump while the version is 0.x.
2. Update `qslicer/README.md` (the PyPI page) if the CLI or the API changed. Commit, merge to `main`, push to both GitLab and GitHub.
3. On GitHub, Actions > Release > Run workflow on `main`. This publishes to TestPyPI. Check it installs:
   ```bash
   pip install -i https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple/ qslicer
   ```
4. Tag the same commit and push the tag. The workflow publishes to PyPI.
   ```bash
   git tag v0.2.1
   git push github v0.2.1
   git push origin v0.2.1
   ```
5. Update the version where the wiki mentions it ([Home](Home), [Handoff](Project-Documentation/Handoff)).

A version number can be uploaded only once, even after it is deleted, so a fix after a release is a new version. The workflow stops before publishing if the tests fail or the tag does not match `__version__`.
