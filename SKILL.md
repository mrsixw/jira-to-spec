---
name: jira-to-spec
description: Turn an agreed conversation or feature request into a Jira-ready specification using a project profile, publishing only after explicit approval. Use when the user asks to write up, spec or raise a feature as a Jira specification.
---

# Jira to specification

Produce a Jira-ready specification whose claims can be traced to agreed source
material. Drafting and publishing are separate stages.

For every Jira read and write in this workflow, use `jira-access` to select
and authenticate the transport where it is installed; otherwise use the
configured native Jira transport, with a configured CLI adapter as the
fallback.

## Build the draft from evidence

1. Read [the Jira project profile contract], then load the target project's
   profile and confirm its contract version. Take the profile the user names;
   otherwise load the one an installed skill that declares itself the target
   project's profile provider supplies, or the local Jira adapter's. Only when
   none exists, ask the user for one and stay in draft mode.
2. Read the existing issue, source documents, repository context, and related
   work. Separate source facts, user decisions, and working assumptions.
3. Draft the problem, affected users, user-visible behaviour, solution boundary,
   implementation decisions, test approach, acceptance criteria, risks, and
   explicit non-goals.
4. Identify every claim that still needs confirmation rather than filling gaps
   with plausible detail.

## Keep mutation explicit

Show the complete draft and an exact operation preview: source evidence, target
project, issue type, labels, components, priority, assignee, and whether the
operation creates or updates an issue. Wait for explicit approval of that
preview.

Live reads may use the configured transport before approval; keep every write
on dry-run or fixture transport until approval. The mutation boundary includes
create, update, transition, assign, comment, link, and parent changes. Descriptions and
comments follow the user's standing rules for issue content and attribution.

After publishing, read the issue back and report the key, URL, resulting
metadata, and any mismatch or partial failure. If the profile, metadata,
authority, or transport is missing, remain in draft mode and state the blocker.
Never store credentials in the skill or its artefacts.

---

[the Jira project profile contract]: references/jira-profile-v1.md
