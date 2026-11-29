+++
id = "I-013"
title = "fleet.toml stale — engine-*/tool-sdkgen-*/ext-sdkgen names predate renames; renamed repos ungated"
status = "open"
created = "2026-11-29"
owner = "devin"
priority = "high"
+++

ci-gate fleet.toml lists handl-lang/engine-typecheck-nbe, tool-sdkgen-*, ext-sdkgen but repos are now tool-typecheck-*, tool-codegen-*, ext-codegen etc. Pushes to renamed repos either 400 at ci-job create or never match a spec — tool-typecheck-nbe/handl and other renamed repos have had NO CI coverage. Sync fleet keys + ci-ingress repos[] with current repo names (scripts/fleet-add-9aia.py pattern).
