# 20 — Managing the platform (admins)

Day-to-day admin work on a running site: who sees a course, who can enroll, what it costs,
membership tiers, switches, purchases, and removing courses. No code, no deploy. Every change here
takes effect immediately unless it says otherwise.

Runbook 05 covers *building* a course. This page covers *running* one.

---

## TL;DR

| I want to… | Where | Section |
|---|---|---|
| Show a course only to students / teachers / staff | Studio → Advanced Settings → `membership_audience` | §2 |
| Require a membership tier | Studio → Advanced Settings → `membership_required_level` | §3 |
| Sell a course | Django admin → Course modes → **Price** | §4 |
| Sell a course that no plan includes | Price it, leave the required level empty | §4.4 |
| Hide a course from the catalog completely | Studio → Advanced Settings → Course Visibility In Catalog | §5 |
| Change a user's account type or tier | Django admin → User memberships | §6 |
| Rename or add a tier | Django admin → Membership levels | §7 |
| Turn payments off | Django admin → Waffle switches → `payments_off` | §8 |
| See purchases and subscriptions | Django admin → Course purchases / Membership payments | §9 |
| Delete a course | `delete_course` on the server | §10 |

**Two rules that catch people out:**

- **Each environment has its own data.** Prod, staging, k-12 and training demo each have their own
  database. A change on staging does nothing on prod.
- **Studio fields apply on publish.** Change an Advanced Setting, then **publish** the course (any
  publish). Until then nothing changes.

### Where things are

| | URL |
|---|---|
| Django admin (LMS) | `https://<lms-host>/admin/` |
| Studio | `https://studio.<lms-host>/` (staging: `https://studio.staging.stemquestacademy.com/`) |
| Course modes | `https://<lms-host>/admin/course_modes/coursemode/` |
| SQA models (memberships, levels, purchases…) | `https://<lms-host>/admin/sqa_django_app/` |
| Waffle switches | `https://<lms-host>/admin/waffle/switch/` |

LMS hosts: prod `lms.stemquestacademy.com`, staging `staging.stemquestacademy.com`, k-12
`k-12.stemquestacademy.com`, training demo `training-demo.stemquestacademy.com`.

---

## 1. The three things that decide what a learner gets

| Question | Set by | Course side | Learner side |
|---|---|---|---|
| **Can they see it?** | audience | Studio `membership_audience` | their **account type** |
| **Can they enroll?** | tier | Studio `membership_required_level` | their **membership level** |
| **Can they buy it?** | price | the audience mode's **Price** | — |

They are independent. A course can have any mix of the three.

Staff and superusers (`is_staff` / `is_superuser`) see every course and are never blocked.

---

## 2. Who can see a course: the audience

Each learner has one **account type**. Each course can name one **audience**. With the
`catalog_filter` switch on, a learner only sees courses for their audience.

| Account type (user) | Course audience mode | Display name on course rows |
|---|---|---|
| `student` | `sqa-students` | SQA Students |
| `teacher-pd` | `sqa-pd` | SQA PD |
| `professional` | `sqa-professional` | SQA Professional |
| `scient-staff` | `corporate-scient` | Corporate Scient |

In the Course modes list, go by the **slug** column; the Mode dropdown's wording can differ
slightly from these names.

New account types (another company, another school) are added in Django admin → **Account type
mappings**: one row = one account type + its course mode. No code.

### Set a course's audience

1. Studio → the course → **Settings → Advanced Settings**.
2. Find **Other Course Settings** and set it to, for example:
   ```json
   {
     "membership_audience": "student"
   }
   ```
   Use the **account type** (`student`, `teacher-pd`, `professional`, `scient-staff`), not the mode slug.
3. Save, then **publish** the course.

On publish this creates the matching course mode (e.g. `sqa-students`) and **deletes any other
audience mode** on that course.

### Rules

- **No audience = visible to everyone.** Courses without an audience mode are shown to all
  account types (the filter is "fail-open").
- **Adding an audience hides the course from everyone else.** Give HACK101 the `student` audience and
  it disappears for teachers, professionals and Scient staff.
- **Learners with no active membership, or an unknown account type, count as `student`.**
- A learner sees **one** audience. A Scient staff account does not also see student courses.
- 🚨 **Changing or clearing the audience deletes the old audience mode, and its price with it.** If
  the course was for sale, set the price again on the new mode (§4).

---

## 3. Who can enroll: the required tier

Needs the `gate_enrollment` switch **on**. It is on in staging; **off on prod** (every prod course is
open until we switch it on).

1. Studio → **Advanced Settings → Other Course Settings**:
   ```json
   {
     "membership_audience": "student",
     "membership_required_level": "silver"
   }
   ```
2. Save, then **publish**.

- The value is a **level slug** (§7). A learner at that rank **or higher** can enroll.
- Empty or missing = no tier needed (but see §4.4: a price with no tier makes it buy-only).
- An unknown slug is ignored and the old requirement stays. Check the spelling.
- `membership_required_tags` (comma-separated, e.g. `"teacher-pd,corp:acme"`) also exists: the
  learner needs **all** the listed tags. Rarely needed; the audience usually does the job.
- **It only checks new enrollments.** Learners already enrolled keep their access when you add or
  raise a tier.
- You can also set the requirement directly in Django admin → **Course membership requirements**.
  The next Studio publish overwrites it from Advanced Settings.

---

## 4. Selling a course: the price

A learner can buy one course outright, for life, without a membership. Checkout is our Stripe
page; nothing to set up in Stripe per course.

> Status: built and tested on **staging**. Not on prod yet (needs live Stripe keys, and
> `payments_off` is on there).

### 4.1 Set a price

1. Go to **Course modes**: `/admin/course_modes/coursemode/`.
2. Search for the course (e.g. `CS101`).
3. Open the row for the audience you want to sell to (table in §2).
4. Set **Price** (e.g. `49`). Leave **Currency** as `usd`.
5. **Save.** Live immediately.

Only change those two fields. Leave **Upgrade Deadline**, **Lock upgrade deadline**, **Verification
Deadline** and the **SKU** fields as they are.

### 4.2 The course has no audience mode yet

For example HACK101, HACK102 and SQA001 on staging. Two ways:

- **Preferred:** set `membership_audience` in Studio and publish (§2). That creates the mode at
  price 0. Then price it (§4.1).
- **In admin:** **Add course mode** → Course: the full key (`course-v1:SQA+HACK101+2026_T3`), Mode:
  e.g. *SQA Students*, Display name: *SQA Students*, Price, Currency `usd`.

> ⚠️ **Either way, this also changes who can see the course** (§2): from everyone to that audience
> only.

### 4.3 What a price does

| Course setup | Who gets in |
|---|---|
| No price, no tier | everyone |
| Tier, no price | members at that tier or above |
| Tier + price | those members, **or** anyone who buys it |
| **Price, no tier** | **only buyers** (§4.4) |

- The price is **per audience**: a price on `corporate-scient` is offered to Scient staff only.
  To sell DEV101 to students, price its **SQA Students** mode.
- Catalog cards show a price tag only to learners who would need to buy (not to members the
  course is already included for, not to owners).
- The **Buy** button is on the course's about page, shown when the learner can't enroll otherwise.

### 4.4 Buy-only courses

**A price with no required tier = sold individually only.** No plan includes it, Platinum and
Enterprise included. Only buyers (and staff) get in. The about page says "Sold individually" and
shows only Buy.

So before pricing a course that has no tier, be sure you mean that. Learners already enrolled keep
access; setting the Price back to `0` reopens it.

### 4.5 Stop selling

- **Set Price to `0`.** The Buy option disappears; members keep getting in through their tier.
- **Don't use Upgrade Deadline to stop a sale.** After that date nobody can enroll through that mode,
  members included. (Already-enrolled learners keep access.)
- **Price changes only affect future purchases.** Past buyers keep the course and what they paid.

### 4.6 Don't

- Don't price **Audit, Honor, Verified, Professional** or any other stock Open edX mode. Open edX
  treats those as its own paid seats, and a priced Professional or Honor mode blocks normal
  enrollment.
- Don't fill in SKU fields. They belong to Open edX's ecommerce service, which we don't use.
- While `payments_off` is on, prices are hidden and nothing can be bought.

---

## 5. Hiding a course completely

These are stock Open edX settings (Studio → Advanced Settings). Use them when a course should not
be listed at all, whatever the audience.

| Setting | Use |
|---|---|
| **Course Visibility In Catalog** | `both` (default: listed and about page), `about` (not listed; about page by direct link), `none` (neither) |
| **Invitation Only** | `true`: only learners enrolled by staff get in |
| **Enrollment Start / End** (Schedule & Details) | the window when enrollment is open |

To retire a course without deleting it: Course Visibility `none` + an Enrollment End in the past.
Enrolled learners keep access.

---

## 6. A learner's account type and tier

Django admin → **SQA Django App → User memberships** → search the username.

| Field | What it does |
|---|---|
| **Account type** | which audience they see (§2) |
| **Level** | their tier (§3) |
| **Is active** | must be ticked. An inactive membership is treated as **no membership**: student audience, no tier |

Watch for **look-alike accounts**: search by email too and check you have the one they log in with.
(Staging once had `ayeshaabbas` and `ayeshaabbastest` with swapped-looking emails; the edit went to
the wrong one.)

- Self-signups get the free tier automatically while `auto_assign` is on.
- Users created from the shell or by import skip that, so they have **no membership** until you add
  one.
- Paid tiers are normally set by Stripe. Editing a paid member's level by hand does not change what
  Stripe bills.

---

## 7. Membership tiers

Django admin → **Membership levels**. Stored in each environment's database; deploys never
overwrite your edits.

| Slug | Name | Rank |
|---|---|---|
| `bronze` | Bronze (free) | 0 |
| `silver` | Silver | 1 |
| `platinum` | Platinum | 2 |
| `enterprise` | Enterprise | 3 |

> Staging has these. **Prod and k-12 still have the old `free` / `basic` / `premium`** until the
> tiers rollout (migrations 0010 + 0012).

- **Safe:** display name, description.
- **Rank decides access.** A course needing rank 2 admits rank 2 and above. Changing a rank changes
  access to existing courses.
- **The free tier is whichever has the lowest rank**, not a slug.
- **Don't rename slugs by hand.** Courses name their tier by slug in Studio, and Stripe maps each
  price to a slug (`SQA_STRIPE_PRICE_TO_LEVEL`). A rename needs a migration plus the server's price
  map changed in the same deploy (runbook 14).
- **Prices for tiers are in Stripe**, not here.

Not to be confused with **Beginner / Intermediate / Advanced**: those are course difficulty levels
on catalog cards (`SQA_CATALOG_LEVELS`), not tiers.

---

## 8. Switches

Django admin → **Waffle → Switches**. All take effect immediately unless noted.

| Switch (`sqa_django_app.…`) | On means | Prod today |
|---|---|---|
| `gate_enrollment` | tiers and buy-only are enforced; Studio tier syncs on publish | **off** |
| `catalog_filter` | learners see only their audience's courses; Studio audience syncs on publish | on |
| `auto_assign` | new signups get the free tier | on |
| `payments_off` | memberships and purchases hidden; checkout refused (403) | **on** |
| `api_billing` | Stripe checkout and plan APIs (restart to apply) | on |
| `api_membership` | membership API used by the payment page (restart to apply) | on |
| `api_enrollment` | enroll / unenroll API endpoints | on |
| `api_proxy` | SQA proxy-token endpoints and page | on |
| `api_pathway` | learning-pathway endpoints and completion tracking | off |

Switches named for the "off" state (`payments_off`) exist so a new environment keeps payments on by
default. Runbook 04 §4 has the switch gotchas.

---

## 9. Payments: where the records are

Django admin → **SQA Django App**:

- **Course purchases:** one row per bought course: user, course, amount, Stripe ids, status
  (`paid` / `refunded`).
- **Membership payments:** subscriptions: user, level, status, period end, cancel-at-period-end.
  Filter by status or level; search by username, email or Stripe id.

Rules:
- **Refunds:** refund in the **Stripe dashboard**, not here. Any refund (full or partial) marks the
  purchase `refunded` and unenrolls the learner, unless their tier still lets them in. Needs the
  `charge.refunded` event on the Stripe webhook.
- **Don't edit Stripe ids or statuses by hand.** Stripe's webhook owns them.
- A purchase is for life: it outlives a membership that lapses.

---

## 10. Deleting a course

Permanent. Export it first if there's any doubt (Studio → Tools → Export).

```bash
# on the box for that environment (prod: VPS 1, staging/k-12: VPS 2); namespace per environment
yes | kubectl exec -i -n openedx deploy/cms -- \
  ./manage.py cms delete_course "course-v1:ORG+CODE+RUN" --remove-assets
```

- `yes |` answers its confirmation prompts. Roughly a minute per course.
- Namespaces: prod and staging `openedx`, k-12 `openedx-verawood`, training demo `openedx-demo`.
- VPS 1 is shared by prod and demo: run deletes one at a time, never in parallel.
- Afterwards, check the course is gone from Studio's course list and the catalog.

---

## What's next

- Building a course → **05-creating-and-managing-courses.md**
- Switches and settings in depth → **04-admin-and-user-management.md**
- Stripe, price maps and webhooks → **14-stripe-payments-integration.md**
