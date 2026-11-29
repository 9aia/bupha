+++
id = "I-014"
title = "ci-ingress enqueues ci-jobs for non-fleet refs (project branch) — poisoned outbox entries"
status = "done"
created = "2026-11-29"
owner = "devin"
priority = "med"
done = "2026-11-29"
+++

Push to handl-lang/host project branch created a ci-job with ref=refs/heads/project; spec-armed plane rejects it (fleet branch=main), entry retried 5x then went dead in hub outbox. Filter non-matching refs at ingress or teach fleet spec expected refs — myco project branches push often.

## Resolution

Fixed at ingress: ci.ingress.webhook now sets push_refs=[refs/heads/main, refs/heads/master, refs/heads/docs] — the github-webhook driver's per-route filter (peregrin ee8f4426) answers 200 'ignored: no-op event' for any other push ref, so project/feature/tag pushes never become push events, let alone ci-job creates. Fleet refs verified against deployed ~/.config/bupha/bundles fleet.tomls (main/master/docs only). Residual documented in README: pull_request deliveries have no base_ref filter — a PR to a non-fleet base can still 400. Commit c19c153 on main; bundles bumped to 0.3.12 — deploy = tamias install + tamias deploy ci-ingress (store → running campaign reads store).
