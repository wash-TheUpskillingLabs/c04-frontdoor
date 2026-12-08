# Mentor Role Check 2026-12-07

**Question:** Where do `mentor` roles show up in OLOS, if at all, and how are they used?

**Answer:** Mentors appear in six places in the data, but none of them drives behavior. OLOS records *interest* in mentoring, in three separate places that aren't linked (the signup choice, a field-survey answer, and nominations), and it tags stories. A `mentor` role and a Mentor Agreement exist in the schema, but nothing writes them. The mentor flow they were built for doesn't exist, and the role carries no permissions. Nothing records who mentored whom, or when.

**Scope:** c04-olos `main` at [`ca543cc`](https://github.com/wash-TheUpskillingLabs/c04-olos/tree/ca543cc) (matches `origin/main` as of 2026-12-07): migrations, app and lib code, and docs. The live database was not queried, so row counts (for example, how many people chose Mentor at signup) are unknown.

## Key findings

1. **Only the signup choice is live end to end.** Members can pick "Mentor" at registration or in profile edit. It is stored in `participants.role_intents`, and the directory's "Mentors" filter reads it. Nothing else happens.
2. **The `mentor` role is an empty slot.** `participant_roles` has allowed `'mentor'` since [`00054`](https://github.com/wash-TheUpskillingLabs/c04-olos/blob/ca543cc/supabase/migrations/00054_participant_roles.sql#L12-L16), but no code writes it. The roles API grants only owner, admin, developer and observer ([`route.ts` L22](https://github.com/wash-TheUpskillingLabs/c04-olos/blob/ca543cc/app/api/access/roles/route.ts#L22)). No code turns the signup choice into a role row. The role has no entry in [`ROLE_CAPABILITIES`](https://github.com/wash-TheUpskillingLabs/c04-olos/blob/ca543cc/lib/auth/permissions.ts#L72-L79), so it would give no permissions even if it were granted.
3. **The Mentor Agreement is never recorded.** `agreement_acceptances` allows `doc = 'mentor'` and `source = 'mentor_flow'` ([`00055`](https://github.com/wash-TheUpskillingLabs/c04-olos/blob/ca543cc/supabase/migrations/00055_agreement_acceptances.sql#L4-L19)), meant to be accepted "at mentor publish". The only code that writes acceptances is the ambassador application, which records `doc: "ambassador"` ([`route.ts` L116–118](https://github.com/wash-TheUpskillingLabs/c04-olos/blob/ca543cc/app/api/ambassadors/application/route.ts#L116-L118)).
4. **Survey mentor interest isn't linked to members.** `survey_responses.mentor_interest` is shown in the admin/poderator results table and its CSV export, but nothing acts on it. The Civics backfill stored `participant_id = NULL` ([`00090` L114](https://github.com/wash-TheUpskillingLabs/c04-olos/blob/ca543cc/supabase/migrations/00090_backfill_civics_survey_responses.sql#L113-L116)), so matching those answers to people means matching by name or email.
5. **The mentor design is waiting on decision D3, which is still open.** The roadmap's §2.8 (mentors table and onboarding flow) depends on it.

## Each place mentors appear

| # | Where | What it is | Written by | Read by |
| --- | --- | --- | --- | --- |
| 1 | `participants.role_intents` ([`00031` L11–12, L33–35](https://github.com/wash-TheUpskillingLabs/c04-olos/blob/ca543cc/supabase/migrations/00031_funnel_registration_fields.sql#L11-L35)) | The "Mentor" signup choice: "Share what you know — office hours, workshops, and the occasional rescue." ([`funnel.tsx` L186–190](https://github.com/wash-TheUpskillingLabs/c04-olos/blob/ca543cc/app/(auth)/register/funnel.tsx#L186-L190)) | Registration funnel ([`route.ts` L175](https://github.com/wash-TheUpskillingLabs/c04-olos/blob/ca543cc/app/api/registrations/funnel/route.ts#L175)); profile edit ([`participants-update.ts` L99](https://github.com/wash-TheUpskillingLabs/c04-olos/blob/ca543cc/lib/validations/participants-update.ts#L99)) | Directory "Mentors" filter ([`directory-search.tsx` L46, L152](https://github.com/wash-TheUpskillingLabs/c04-olos/blob/ca543cc/app/(dashboard)/directory/directory-search.tsx#L152)); profile and directory labels; ambassador coordinator view |
| 2 | `participant_roles.role = 'mentor'` ([`00054`](https://github.com/wash-TheUpskillingLabs/c04-olos/blob/ca543cc/supabase/migrations/00054_participant_roles.sql#L12-L16); kept in `00064` and `00104`) | A "member role", alongside upskiller, volunteer and events | **Nothing** | Nothing. Deliberately left out of the authority contacts export ([`people-contacts.ts` L48–60](https://github.com/wash-TheUpskillingLabs/c04-olos/blob/ca543cc/lib/admin/people-contacts.ts#L48-L60)) |
| 3 | `agreement_acceptances.doc = 'mentor'`, `source = 'mentor_flow'` ([`00055`](https://github.com/wash-TheUpskillingLabs/c04-olos/blob/ca543cc/supabase/migrations/00055_agreement_acceptances.sql#L4-L19)) | A separately versioned Mentor Agreement | **Nothing** | Nothing |
| 4 | `survey_responses.mentor_interest` ([`00053` L73](https://github.com/wash-TheUpskillingLabs/c04-olos/blob/ca543cc/supabase/migrations/00053_field_survey_intake.sql#L73); question seeded in [`00061` L132–137](https://github.com/wash-TheUpskillingLabs/c04-olos/blob/ca543cc/supabase/migrations/00061_survey_question_builder.sql#L132-L137)) | "Interested in mentoring in the Civics & Elections Build Cycle?" The schema calls it a "recruiting side-channel" | Field survey form ([`survey-response.ts` L128–129](https://github.com/wash-TheUpskillingLabs/c04-olos/blob/ca543cc/lib/validations/survey-response.ts#L128-L129)); Google Form backfill ([`00090`](https://github.com/wash-TheUpskillingLabs/c04-olos/blob/ca543cc/supabase/migrations/00090_backfill_civics_survey_responses.sql#L18)) | Survey results table and CSV export, for admins and assigned poderators ([`survey-results.ts`](https://github.com/wash-TheUpskillingLabs/c04-olos/blob/ca543cc/lib/content/survey-results.ts#L13-L31)). Display only |
| 5 | `nominations.nomination_type = 'mentor'` ([`00010` L13](https://github.com/wash-TheUpskillingLabs/c04-olos/blob/ca543cc/supabase/migrations/00010_pulse_check_v2.sql#L13), [`00017` L23](https://github.com/wash-TheUpskillingLabs/c04-olos/blob/ca543cc/supabase/migrations/00017_add_nominations_if_missing.sql#L23)) | Nominating someone as an upskiller, mentor or advisor | Only inside a pulse check | No follow-up flow |
| 6 | `spotlights.tag = 'mentor'` ([`00051` L22](https://github.com/wash-TheUpskillingLabs/c04-olos/blob/ca543cc/supabase/migrations/00051_spotlights.sql#L22)) | Editorial tag on stories | Content admin | Stories page filter |

Mentors also appear in plain copy with no data behind it:
- the Get Involved pages
- the "Mentor Intensive" label on weeks 9–10 of the cycle phase indicator ([`cycle-phase-indicator.tsx` L48–49](https://github.com/wash-TheUpskillingLabs/c04-olos/blob/ca543cc/app/(dashboard)/cycles/cycle-phase-indicator.tsx#L48-L49))
- the sample "Mentor office hours" event in `00034`
- the region page's "Mentor A Pod" link, which only opens an email ([`doors.ts` L130](https://github.com/wash-TheUpskillingLabs/c04-olos/blob/ca543cc/lib/region/doors.ts#L130))

## What the repo docs planned

- **`docs/OLOS-roadmap.md` §2.8, "Mentors table + onboarding flow"** depends on **D3** (L317): either a separate `mentors` table, or keeping mentors in `participants` with a `participant_type` enum. Status: **OPEN**. `supabase/CLAUDE.md` also defers "mentor-specific lists" and the `mentors` table to D3.
  - *Naming collision:* `docs/roadmap/next-sprint.md` has an unrelated **D3** (issue #433, pruning dead enrollment terms). Keep the two apart when this is picked up.
- **`docs/roadmap/personas-and-journeys.md` §3.5, Mentor:**
  - *Today:* "Nothing. `role_intents` and `mentor_interest` are collected and drive no flow." The work-day retro adds that mentors couldn't plug in because each day's structure lived in the hosts' heads.
  - *Gap:* the planned mentor profiles, mentor requests and testimonials are unscheduled.
  - *Suggested lighter first version:* an admin list of people who chose Mentor, a "mentor briefing" page per event or pod, and a log of outreach.
  - *Voice:* "brief and time-boxed; 'here is the one thing this pod is stuck on'."
  - *Proposed loop:* "You unblocked Pod Solar on Aug 15 → they shipped → here is their spotlight."
- **`docs/audit/GAP_AUDIT.md`** lists as missing: mentor profiles, mentor testimonials, the mentor button on profiles, the "mentor request" on the project canvas, and a mentor flag in the poderator's member drawer.

## Relation to the forms analysis

This matches what the participant forms analysis (see *User Maturity Analytics* on the research index) found: mentoring is missing from the data. In both the forms export and OLOS, only **interest** exists:
- a role intent at registration
- a yes/no on the field survey
- nominations

None records an actual mentoring tie (who, which pod or person, when, what topic). A simple mentoring log (who, when, and the topic) would be the first real source of that.

Related: [OLOS roles and where they are enforced](/research/olos-roles/olos-roles/) shows the same `mentor` intent and role among the stored roles, flags and member intents.

## Open questions for January

1. **Resolve D3.** Separate `mentors` table, or `participant_type` / `participant_roles` on `participants`? The `participant_roles` slot already exists, which leans toward the second option.
2. **Should the signup choice grant the role?** Either `role_intents` containing `mentor` produces a `participant_roles` row (perhaps after the Mentor Agreement is accepted), or the intent stays separate from the granted role.
3. **Mentor Agreement:** does the document exist, and where in a flow would `mentor_flow` acceptance happen?
4. **Link the three interest signals.** Signup intent, survey `mentor_interest` (survey answers have `participant_id` NULL) and mentor nominations. Is a matching or review step needed before any outreach?
5. **What to record about actual mentoring:** start with the lighter version (an outreach or mentoring log), or go straight to profiles, requests and testimonials?
6. **Live counts:** query the database for how many people have `mentor` in `role_intents` and `mentor_interest = true`, to size the pool.
