+++
id = "I-013"
title = "fleet.toml stale — engine-*/tool-sdkgen-*/ext-sdkgen names predate renames; renamed repos ungated"
status = "done"
created = "2026-11-29"
owner = "devin"
priority = "high"
done = "2026-11-29"
+++

ci-gate fleet.toml lists handl-lang/engine-typecheck-nbe, tool-sdkgen-*, ext-sdkgen but repos are now tool-typecheck-*, tool-codegen-*, ext-codegen etc. Pushes to renamed repos either 400 at ci-job create or never match a spec — tool-typecheck-nbe/handl and other renamed repos have had NO CI coverage. Sync fleet keys + ci-ingress repos[] with current repo names (scripts/fleet-add-9aia.py pattern).

## Resolution

fleet.toml + ci-ingress main.yaml synced to current GitHub names (commit d546414, bupha 0.3.13): 35 renames verified via gh api redirects (engine-*→tool-*/exec-*, *-sdkgen-*→tool-codegen-*/ext-codegen, mlopt-product→kit-product, host-tensor→lib-tensor-native, lib-ip-c→lib-ip-native, lib-http-route→lib-http-router); dropped superseded engine-sdkgen-* dupes + 16 deleted repos. secret_env names kept — cuora secrets + live hook secrets unchanged. Deploy still needed: tamias install + tamias deploy ci-gate/ci-ingress + restart bupha-watch/bupha-worker/peregrin-campaign. Follow-up: 22 genuinely-new repos (bench, c, kit-pipeline, lib-*, tool-codegen-aten/ffi/onnx/openapi, tool-compile-onnx/python/tensor, web, project, ext-codemod, tool-codemod) still uncovered — need fleet-sync.py --apply --webhooks (creates cuora secrets + GH hooks).
