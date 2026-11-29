+++
id = "I-014"
title = "ci-ingress enqueues ci-jobs for non-fleet refs (project branch) — poisoned outbox entries"
status = "open"
created = "2026-11-29"
owner = "devin"
priority = "med"
+++

Push to handl-lang/host project branch created a ci-job with ref=refs/heads/project; spec-armed plane rejects it (fleet branch=main), entry retried 5x then went dead in hub outbox. Filter non-matching refs at ingress or teach fleet spec expected refs — myco project branches push often.
