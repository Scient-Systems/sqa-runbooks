# 01 · Set up your computer (one time)

This gets a Windows computer ready to run Open edX: WSL2, Docker, Tutor 22 and our repos. You do
it once per computer. It takes 2 to 3 hours. Most of that is the first image build, which runs on
its own.

We use WSL2 with Ubuntu, and all code lives in the Linux home folder (`~/`). Tutor does not work
well on plain Windows: file paths, permissions and file watching all break. Code under `/mnt/c/`
is slow and does not reload when you edit it.

---

## 1. Install WSL2 and Ubuntu

Open PowerShell as administrator and run:

```powershell
wsl --install -d Ubuntu-22.04
```

Restart if Windows asks. Open Ubuntu and pick a username and password. Then check it in
PowerShell:

```powershell
wsl --list --verbose
```

Ubuntu-22.04 should show STATE `Running` and VERSION `2`.

If `wsl --install` hangs, turn on the Windows features "Virtual Machine Platform" and "Windows
Subsystem for Linux", restart, and run it again.

## 2. Install Docker Desktop

Install Docker Desktop for Windows. Then go to Settings > Resources > WSL Integration and turn it
on for Ubuntu-22.04.

Check it in the Ubuntu terminal:

```bash
docker ps
```

This must work without `sudo` and without a permission error. If Docker cannot see Ubuntu,
restart Docker Desktop after you turn on the integration.

Docker keeps its images on drive C: by default, and the LMS image alone is about 4 GB. If C: is
short on space, move it before the first build: Settings > Resources > Advanced > Disk image
location.

## 3. Install system packages

Ubuntu 22.04 comes with Python 3.10. Our plugin works with it.

```bash
sudo apt update
sudo apt install -y python3-pip python3-venv git make
```

## 4. Install Tutor

```bash
pip install --user "tutor[full]>=22,<23"
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
tutor --version          # should print 22.x
```

**Careful:** Tutor is installed in `~/.local/bin`. A non-login shell such as
`wsl -e bash -c "..."` does not have that folder on its path, so `tutor` is not found. Use a
login shell instead: `wsl -e bash -lc "..."`.

## 5. Clone the repos

Clone everything into your Linux home folder. Never clone under `/mnt/c/`.

```bash
cd ~
git clone https://github.com/Scient-Systems/sqa_django_app.git
git clone https://github.com/Scient-Systems/frontend-app-sqa-payment.git
git clone https://github.com/Scient-Systems/tutor-indigo.git
git clone https://github.com/Scient-Systems/brand-openedx.git
git clone https://github.com/Scient-Systems/sqa-homepage.git
git clone https://github.com/Scient-Systems/sqa-proxytoken-service.git

# Our theme repos are not on their default branch:
git -C ~/tutor-indigo checkout verawood/indigo
git -C ~/brand-openedx checkout verawood/indigo
```

Check that the plugin landed in the right place:

```bash
ls ~/sqa_django_app/SQA_PLUGIN_CONTEXT.md
```

Course content is in `~/silly_bot_course_project`.

Some repos are private, so you need a GitHub personal access token with `repo` scope. Save it
once:

```bash
git config --global credential.helper store
```

Then clone a private repo and paste the token when Git asks for a password. Git saves it in
`~/.git-credentials`. To push changes to files in `.github/workflows/`, the token also needs
`workflow` scope, which only a classic token has. SSH is not set up.

## 6. Create the Tutor config

```bash
tutor config save
tutor config printroot     # should print a path inside WSL, such as /home/<you>/.local/share/tutor
```

## 7. Install the plugin for quick tests

This lets you run the plugin's tests with `pytest` without starting the LMS. Installing the
plugin inside the LMS is in runbook 03, section 4.

```bash
cd ~/sqa_django_app
pip install -e ".[test]" --timeout 120
pytest tests/ -v           # should pass
```

### Install problems we already fixed

These are fixed in the repo. They are listed so you recognise them if they come back.

- `opaque-keys` is not on PyPI. The package is called `edx-opaque-keys`.
- Django must stay pinned in `requirements/base.in` (`Django>=4.2,<5.3`). Without the pin, pip
  tries every Django release and takes over 30 minutes.
- The project template set `python_requires=">=3.12"`, which blocks Python 3.10. We changed it to
  `>=3.8`.
- On Python 3.10, use `edx-opaque-keys` 2.12.0. Version 2.13.0 and later need Python 3.11.

  ```bash
  pip install "edx-opaque-keys==2.12.0"
  ```

  **Careful:** do not add this pin to `requirements/constraints.txt`. The LMS container runs
  Python 3.12 and reads that file too. The pin would downgrade the LMS copy, and the LMS would
  stop starting with `ImportError: cannot import name 'CollectionKey'`.

## 8. Check everything at once

```bash
wsl -e bash -lc "docker ps >/dev/null && tutor --version && test -f ~/sqa_django_app/SQA_PLUGIN_CONTEXT.md && echo OK"
```

If it prints the Tutor version and `OK`, the computer is ready.

---

## Next

- How Tutor works: [02 · How Tutor works](02-tutor-architecture-explained.md)
- Build and start the platform: [03 · Run Open edX on your computer](03-running-openedx-locally.md).
  The first `tutor dev launch` builds the LMS image from scratch and takes 1 to 2 hours.
