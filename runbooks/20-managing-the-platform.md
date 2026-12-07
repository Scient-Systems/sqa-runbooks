# 20 — Managing the platform

How to manage courses, users and payments on a live site. Everything here is done in Studio or
the Django admin. No code and no deploy.

Each site (prod, staging, k-12, training demo) has its own data. A change on staging does not
change prod.

---

## Quick links

| What | Where |
|---|---|
| Studio | `https://studio.<site>/` |
| Django admin | `https://<site>/admin/` |
| Course prices | `https://<site>/admin/course_modes/coursemode/` |
| Users, plans, purchases, plan payments | `https://<site>/admin/sqa_django_app/` |
| User accounts | `https://<site>/admin/auth/user/` |
| Switches | `https://<site>/admin/waffle/switch/` |

`<site>` is `lms.stemquestacademy.com` (prod), `staging.stemquestacademy.com` (staging),
`k-12.stemquestacademy.com` or `training-demo.stemquestacademy.com`.

---

## 1. Course settings in Studio

Most course settings live in one box in Studio:

**Studio → open the course → Settings → Advanced Settings → Other Course Settings**

Type the settings inside curly brackets. Example with every setting:

```json
{
  "level": "Beginner",
  "tags": ["AI", "Python"],
  "membership_audience": "student",
  "membership_required_level": "silver"
}
```

Then click **Save changes** and **publish** the course. Settings only take effect after a publish.

Add only the settings you need. Leave out the rest.

### What each setting does

| Setting | What it does | Values |
|---|---|---|
| `level` | The level shown on the catalog card. Learners can filter by it. Does not limit access. | `Beginner`, `Intermediate` or `Advanced` |
| `tags` | Topics shown on the card. Learners can filter by them. Does not limit access. | `["AI"]` or `["AI", "Python"]` |
| `membership_audience` | Who sees the course in the catalog. | `student`, `teacher-pd`, `professional` or `scient-staff` |
| `membership_required_level` | The plan a learner needs to enroll. | `bronze`, `silver`, `platinum` or `enterprise` |

### Audience: who sees the course

- **No audience:** everyone sees the course.
- **With an audience:** only learners of that type see it.
- A learner's type is set on their account (section 5).
- Learners without a membership count as `student`.

**Careful:** changing the audience removes the course's price. Set the price again after (section 2).

### Required level: who can enroll

- Learners on that plan **or a higher one** can enroll. From low to high: Bronze, Silver,
  Platinum, Enterprise.
- **No required level:** anyone who can see the course can enroll.
- Learners already enrolled keep access if you add or raise the level later.
- Prod still uses the old plan names (`free`, `basic`, `premium`) until the new plans go live there.

**This needs the `gate_enrollment` switch on** (section 7). It is on in staging and **off on prod**,
so every prod course is open right now.

---

## 2. Selling a course

A learner can buy a single course. They keep it for life, with or without a plan.

Works on staging. Not on prod yet: it needs the real Stripe keys first.

### Set a price

1. Open **Course prices** (`/admin/course_modes/coursemode/`).
2. Search for the course, e.g. `CS101`.
3. Open the row for the audience you want to sell to:

   | Row | Sells to |
   |---|---|
   | `sqa-students` (SQA Students) | students |
   | `sqa-pd` (SQA PD) | teachers |
   | `sqa-professional` (SQA Professional) | professionals |
   | `corporate-scient` (Corporate Scient) | Scient staff |

4. Set **Price**, e.g. `49`. Leave **Currency** as `usd`.
5. Click **Save**. It works straight away.

Change only Price. Leave every other field as it is.

### The course has no row to price

The course has no audience yet. Set `membership_audience` in Studio and publish (section 1). That
creates the row. Then set the price.

From then on, only that audience sees the course.

### Who can get in

| The course has | Who can get in |
|---|---|
| no price, no required level | everyone |
| a required level, no price | learners on that plan or higher |
| a required level and a price | learners on that plan or higher, **or** anyone who buys it |
| a price, no required level | **only people who buy it**. No plan includes it. |

The last row is a "sold separately" course. Make sure you mean that before you price a course with
no required level.

### Stop selling

- Set **Price** to `0`.
- Don't use **Upgrade Deadline** for this. It stops everyone from enrolling, members too.
- People who already bought the course keep it.

### Don't

- Don't set a price on any other row (Audit, Honor, Verified, Professional…). Those are Open edX's
  own paid options and they break enrollment for us.
- Don't fill in the SKU fields.

---

## 3. Recommended courses

Recommended courses show first in the catalog. Only superusers can change them.

1. Django admin → **Recommended courses** → **Add**.
2. Pick the course. Save.

Delete the row to stop recommending it. The catalog updates straight away.

---

## 4. Hiding a course

To take a course out of the catalog for everyone, use these Advanced Settings:

| Setting | Effect |
|---|---|
| **Course Visibility In Catalog** | `both`: listed (normal). `about`: not listed, page opens by link only. `none`: not listed, no page. |
| **Invitation Only** | `true`: only learners added by staff can enroll. |

To close a course but keep it: set **Course Visibility In Catalog** to `none` and set an
**Enrollment End** date in the past (Settings → Schedule & Details). Enrolled learners keep access.

---

## 5. A learner's plan and type

Django admin → **User memberships** → search for the username.

| Field | What it does |
|---|---|
| **Level** | their plan |
| **Account type** | which audience's courses they see |
| **Is active** | must be ticked, or the account counts as having no membership |

- New sign-ups get Bronze automatically.
- Accounts made by staff or by import get no membership. Add one by hand.
- Search by email too. Two accounts can have similar names. Make sure you edit the one they log in
  with.
- Changing a paying member's plan here does not change what Stripe charges them.

Staff and admin accounts see every course and can always enroll.

---

## 6. Membership plans

Django admin → **Membership levels**.

| Plan | Code | Order |
|---|---|---|
| Bronze (free) | `bronze` | 0 |
| Silver | `silver` | 1 |
| Platinum | `platinum` | 2 |
| Enterprise | `enterprise` | 3 |

- You can change the **name** and **description** freely.
- Don't change the **code**. Courses and Stripe use it. Changing it needs a developer.
- Don't change the **order** unless you mean to. It decides which plans open which courses.
- Plan prices are set in Stripe, not here.

To add an account type (for example, a new company): Django admin → **Account type mappings** →
**Add**.

---

## 7. Switches

Django admin → **Switches**. A ticked switch is on. Changes apply straight away unless the table
says otherwise.

| Switch | When on | Prod now |
|---|---|---|
| `gate_enrollment` | Required levels and "sold separately" courses are enforced. | off |
| `catalog_filter` | Learners only see their audience's courses. | on |
| `auto_assign` | New sign-ups get Bronze. | on |
| `payments_off` | Plans and course buying are hidden and turned off. | on |
| `api_billing` | Plan checkout works. Needs a restart after a change. | on |
| `api_membership` | The plans page can read memberships. Needs a restart after a change. | on |
| `api_enrollment` | The enroll / unenroll API works. | on |
| `api_proxy` | The proxy-token API works. | on |
| `api_pathway` | Learning pathways work. | off |

All switch names start with `sqa_django_app.`.

---

## 8. Viewing purchases, plans and enrollments

All of these are in the Django admin. Each page has a search box and filters on the right.

### Course purchases

Django admin → **SQA Django App → Course purchases**

Every course someone bought.

| Column | Shows |
|---|---|
| User | who bought it |
| Course id | which course |
| Amount, Currency | what they paid |
| Status | `paid`, or `refunded` |
| Created | when they bought it |

- **Search** by username, email, course id (e.g. `CS101`) or Stripe payment id.
- **Filter** by status.

### Learners' plans

Django admin → **SQA Django App → User memberships**

Every learner's current plan.

| Column | Shows |
|---|---|
| User | the learner |
| Level | their plan (Bronze, Silver, Platinum, Enterprise) |
| Account type | which audience's courses they see |
| Is active | whether the plan counts |
| Start date, End date | when the plan started and ends |

- **Search** by username or email.
- **Filter** by plan, account type or active.

To count learners on a plan: filter by **Level**. The total shows at the bottom of the list.

### Plan payments

Django admin → **SQA Django App → Membership payments**

Every paid plan subscription in Stripe.

| Column | Shows |
|---|---|
| User | who pays |
| Level | the plan they pay for |
| Status | Stripe's status: `active` (paying), `canceled` (ended), `past_due` (a payment failed) |
| Current period end | when the paid month ends |
| Cancel at period end | ticked if they cancelled and it stops at that date |
| Created | when they first subscribed |

- **Search** by username, email or Stripe customer or subscription id.
- **Filter** by status, plan, or cancel at period end.

### Course enrollments

Django admin → **Student → Course enrollments**

Who is enrolled in which course.

- **Search** by username or course id.
- **Filter** by active. An inactive row means the learner left the course or was removed.

### Which courses need which plan

Django admin → **SQA Django App → Course membership requirements**

Each course that needs a plan, and which one. Filter by plan to see every Platinum course, for
example. Change these in Studio (section 1), not here: the next publish overwrites edits made here.

### Refunds

Refund in the Stripe dashboard. The site then marks the purchase `refunded` and removes the
learner's access to that course by itself. Any refund, full or partial, removes access.

Don't edit purchases or plan payments by hand. Stripe updates them.

---

## 9. Learner accounts

Django admin → **Authentication and Authorization → Users** → search by username or email.

### Add an account

Learners normally sign up themselves. To add one by hand:

1. **Users → Add user.** Set a username and password. Save.
2. On the next page, add the **email**. Tick **Active**. Save.
3. Give them a plan: **User memberships → Add** (section 5). Accounts added here get no plan
   by themselves.

### Someone can't log in

| Check | Fix |
|---|---|
| **Active** is not ticked on their user | They never confirmed their email. Tick **Active** and save. |
| They use a different email than you think | Search by email, not only username. |
| They forgot the password | They use "Forgot password" on the login page. Or open their user and use the password link at the top to set a new one. |

### Make someone staff

- **Staff status:** can open the Django admin, and sees and opens every course.
- **Superuser status:** can do everything, including recommended courses.

Only tick these for people who run the platform. A staff account is not a good test account
(section 13).

To let someone teach or edit one course only, add them to that course's team instead: Studio →
the course → **Settings → Course Team**.

---

## 10. Enrolling or removing a learner

In the LMS, open the course → **Instructor** tab → **Membership** → **Batch Enrollment**.

1. Paste usernames or emails, one per line.
2. Click **Enroll**, or **Unenroll** to remove them.

- If the course needs a plan, the learner must have it, or the enrollment is refused. This applies
  to staff-added enrollments too. Give them the plan first (section 5), or a purchase.
- Removing a learner does not refund them. Refunds are done in Stripe (section 8).

To see who is enrolled, use **Course enrollments** (section 8).

---

## 11. Course pages and discussions

Studio → the course → **Content → Pages & Resources**.

| To | Do this |
|---|---|
| Turn discussions on or off | Open **Discussion**, switch it on or off, save. |
| Add a page (e.g. Glossary, Prerequisites) | **Custom pages → New page**. Write it, save. |
| Hide or reorder pages | In **Custom pages**, use the eye icon to hide, drag to reorder. |

Each page shows as a tab at the top of the course. Changes show without a publish.

---

## 12. Deleting a course

Deleting is permanent. Export the course first if you might need it (Studio → Tools → Export).

Run this on the server for that site:

```bash
yes | kubectl exec -i -n <namespace> deploy/cms -- \
  ./manage.py cms delete_course "course-v1:ORG+CODE+RUN" --remove-assets
```

| Site | Server | Namespace |
|---|---|---|
| prod | VPS 1 | `openedx` |
| training demo | VPS 1 | `openedx-demo` |
| staging | VPS 2 | `openedx` |
| k-12 | VPS 2 | `openedx-verawood` |

- It takes about a minute per course.
- On VPS 1, delete one course at a time. Prod and the demo share it.
- Afterwards, check the course is gone from Studio and the catalog.

---

## 13. Testing your changes

Test on staging first. Use a learner account, not staff: staff see and open everything.

| To check | Do this | You should see |
|---|---|---|
| Level and tags | Publish, open the catalog | The card shows them; the filters list them |
| Audience | Log in as a learner of another type | The course is not in their catalog |
| Required level | Log in as a learner on a lower plan, open the course page | "Platinum plan course" and no Enroll button |
| Price | Same learner | A "Buy this course – $49" button |
| Buying | Click Buy, pay with card `4242 4242 4242 4242`, any future date, any CVC | "Course unlocked", then the course opens |

If nothing changes: check that you **published** the course, and that the switch for that feature
is on.

---

## More

- Building a course: **05**
- Admin accounts and settings: **04**
- Stripe setup: **14**
