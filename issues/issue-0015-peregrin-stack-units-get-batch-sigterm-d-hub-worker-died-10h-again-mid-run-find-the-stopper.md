+++
id = "I-015"
title = "peregrin stack units get batch SIGTERM'd (hub+worker died 10h, again mid-run) — find the stopper"
status = "open"
created = "2026-11-29"
owner = "devin"
priority = "high"
+++

peregrin-hub + bupha-worker received orderly SIGTERMs (Result=success) during memory-pressure windows — hub dead 10h on 2026-11-29, worker killed again while running host llvm-cov gate. Restart=always drop-ins applied locally but canonical fix belongs in the pack unit templates. Suspect earlyoom/systemd-oomd or a tamias reconciliation path — investigate what issues the stops.
