# 03 · Run Open edX on your computer

This starts the platform with `tutor dev` and covers the commands you use every day. Do runbook 01
first.

Once it is running:

| What | Address |
|---|---|
| LMS | `http://local.openedx.io:8000` |
| Studio | `http://studio.local.openedx.io:8001` |
| Learner dashboard (MFE) | `http://apps.local.openedx.io:1996/learner-dashboard/` |
| Payment page (MFE) | `http://apps.local.openedx.io:2003/sqa-payment` |

---

## 1. First launch (once, 1 to 2 hours)

```bash
tutor dev launch
```

This builds the images, starts every service and sets up the databases. The first run builds the
LMS image from scratch, so leave it running. At the end it prints an admin username and password.
Write them down.

If it goes wrong:

- It stops at the first step (`docker compose ls`): Docker Desktop has lost its link to WSL.
  Restart Docker Desktop from the Windows tray and run it again.
- It fails partway with a GHCR or network timeout: run it again. Docker keeps the parts it already
  built and carries on from there.

## 2. Daily commands

### Start and stop

```bash
tutor dev start -d lms              # start the LMS in the background
tutor dev logs lms --tail 10        # show the last 10 log lines
tutor dev stop                      # stop everything
tutor dev stop lms                  # stop only the LMS
```

The LMS is ready when the log shows `Starting development server at http://0.0.0.0:8000/`.

### Use exec, not run

```bash
tutor dev exec lms <command>    # use this
tutor dev run  lms <command>    # avoid this
```

`exec` runs the command inside the LMS container that is already running. `run` starts a new,
temporary container, and our plugin is not installed there. In a `run` container,
`migrate sqa_django_app` fails with "No installed app with label 'sqa_django_app'", and the plugin's
settings look empty. Use `exec` for anything that touches the running LMS.

### Restart or recreate

```bash
tutor dev restart lms                          # restart
tutor dev stop lms && tutor dev start -d lms   # recreate
```

A restart reloads the server. It is enough after you edit the plugin's Python files.

Recreate the container after you:

- install a package with pip
- add or remove a mount
- change environment settings

A recreated container starts from a clean copy of the image, so the plugin install is gone.
Install it again (section 4).

### manage.py

Open edX's `manage.py` needs `lms` or `cms` as its first argument:

```bash
tutor dev exec lms python manage.py lms migrate
```

## 3. Create an admin user that can log in

```bash
tutor dev exec lms python manage.py lms createsuperuser
```

**Careful:** `createsuperuser` makes a Django user but no Open edX profile. Logging in then fails
with "User has no profile". Add the profile:

```bash
tutor dev exec lms ./manage.py lms shell -c "
from django.contrib.auth import get_user_model
from common.djangoapps.student.models import UserProfile
u = get_user_model().objects.get(username='<YOURUSER>')
UserProfile.objects.get_or_create(user=u, defaults={'name': '<Your Name>'})
"
```

## 4. Install our plugin in the LMS

Your `~/sqa_django_app` folder is mounted into the containers, so code edits show up without a
rebuild. The mount is set up once per computer. Check whether it exists with `tutor mounts list`.

To set it up:

```bash
# Use this full form. The short form `tutor mounts add ~/sqa_django_app` creates an empty mount.
tutor mounts add "lms,cms,lms-worker,cms-worker:$HOME/sqa_django_app:/openedx/sqa_django_app"
tutor mounts list     # should list all 4 services

# Recreate and install
tutor dev stop lms && tutor dev start -d lms
tutor dev exec lms pip install -e /openedx/sqa_django_app

# Recreate and install a second time
tutor dev stop lms && tutor dev start -d lms
tutor dev exec lms pip install -e /openedx/sqa_django_app
```

You do it twice because the first recreate attaches the mount and the second lets Open edX find
the plugin. The second recreate also removes the first install, so you install again.

After this, `tutor dev restart lms` is enough for Python edits. After the next recreate, install
the plugin again. To keep it installed through rebuilds, add `-e /openedx/sqa_django_app` to the
image requirements (runbooks 06 and 12).

**Careful:** `pip install -e` follows the plugin's `constraints.txt`. A low pin on
`edx-opaque-keys` in that file would downgrade the LMS copy and break `django.setup()`. We keep
that pin out of the file on purpose (runbook 01, section 7).

### Run the plugin's database migrations

```bash
tutor dev exec lms python manage.py lms migrate sqa_django_app
```

Run it again whenever new code adds migrations. Running it twice does no harm.

If it fails with `ModuleNotFoundError` for a new package such as `stripe`, your install is older
than that package. Run `tutor dev exec lms pip install -e /openedx/sqa_django_app` and try again.

### Check that the plugin is running

```bash
curl http://local.openedx.io:8000/sqa/health/
# Expected: {"status":"ok","plugin":"sqa_django_app"}
```

## 5. Load starting data and turn on switches

```bash
# Create the membership levels and other starting data
tutor dev exec lms python manage.py lms sqa_django_app_init

# Turn on the plugin's feature switches (saved in the database)
tutor dev exec lms python manage.py lms shell -c "
from waffle.models import Switch
n = Switch.objects.filter(name__startswith='sqa_django_app.').update(active=True)
print('switches enabled:', n)
"
```

The second command prints how many switches it turned on. It turns on every switch whose name
starts with `sqa_django_app.`, so switches added to the plugin later are included.

**Careful:** the plugin reads the switches in `urls.py` when the server starts. After you change a
switch, run `tutor dev restart lms` so its pages appear. More on switches in runbook 04.

## 6. Add a demo course

Import one in Studio (runbook 05). The usual demo course key is
`course-v1:OpenedX+DemoX+DemoCourse`.

## 7. Checking the plugin

```bash
# Is the plugin registered with Open edX?
tutor dev exec lms python -c "import importlib.metadata as m; print(list(m.entry_points(group='lms.djangoapp')))"

# Is it in INSTALLED_APPS?
tutor dev exec lms python -c "import django; django.setup(); from django.conf import settings; print([a for a in settings.INSTALLED_APPS if 'sqa' in a])"

# What is the running server doing?
tutor dev logs lms --tail 50
```

**Careful:** a check run with `exec` starts a new Python process that loads the code as it is now.
The running server loaded its pages when it started, which may have been before your change. So a
check that passes under `exec` does not prove the server has the change. Use `curl` against the
running server instead.

---

## Next

- Manage users, roles and switches: [04 · Admin & user management](04-admin-and-user-management.md)
- Build or import a course: [05 · Creating & managing courses](05-creating-and-managing-courses.md)
- Learn about the plugin you just installed: [06 · Installing a Django plugin app](06-installing-a-django-plugin-app.md)
