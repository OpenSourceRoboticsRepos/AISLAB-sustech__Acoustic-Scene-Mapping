# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

MATLAB code and data for **I-ASM: Iterative Acoustic Scene Mapping** (Fu et al., IROS 2024). A mobile robot with a
6-microphone array and LiDAR records short clips at K stops; DoA (azimuth) estimates per stop plus the robot pose and an
occupancy map are fed to an iterative *particle filtering -> DBSCAN clustering -> implicit association* cycle that
localizes up to 10 static sound sources. Errors are reported as OSPA distance (cutoff c = 1 m, order p = 1) split into
localization and cardinality components.

## Layout

- `ASM_offline.m` — main evaluation script: loads a pre-computed DoA table (`exp_data/arrangement_<I|II>/azimuth/azEst_<MVDR|GCC-PHAT>.xlsx`), pose table and map, runs the I-ASM cycle until DBSCAN finds no cluster, merges estimates closer than 0.5 m, prints OSPA and plots the map. Arrangement / SSL method are hard-coded in the `loadExperimentData('II', 'MVDR')` call.
- `ASM_online.m` — endless loop watching `exp_data/arrangement_X/audio/*.wav`; for each new file it runs SSL (`functions/SSL.m`), appends to `online/online_azEst_*.xlsx`, re-runs I-ASM over all frames so far and appends OSPA to `online/online_ospa_*.xlsx`.
- `functions/` — `particleFiltering.m` (O(particles x observations) loop per step; up to 2K steps per round), `getMaxClusterFromDBSCAN.m` + `DBSCAN.m` (nested functions), `associateObservations.m`, `mergeClusters.m`, `calculate_OSPA_distance.m` (uses `trackOSPAMetric`, Sensor Fusion & Tracking Toolbox), `initializeParticles.m` (`randsample`), `SSL.m` (MBSS Locate wrapper, mic geometry, nsrce = 4), `munkres.m`.
- `mbss_locate/v2.0/` — Multichannel BSS Locate toolbox (third party, INRIA) used by `SSL.m`.
- `exp_data/arrangement_I` (K = 71 stops, 10 sources, N = 3 DoAs/stop) and `arrangement_II` (K = 40, 10 sources, N = 4): 6-ch 48 kHz wavs, pose (x, y, yaw deg), DoA tables, map (.pgm, 0.05 m/px, origin [-4,-5]), and the authors' OSPA results over 50 runs (`OSPA/ospa_*_CA_WS.xlsx` = I-ASM "CA" vs weighted-sum "WS"; `*_WDP.xlsx` = ablation without distance penalty).

All paths in the upstream scripts are Windows-style (`"functions\"`, `".\exp_data\"`). MATLAB-only dependencies:
`readmatrix`/`writematrix`, `wrapToPi` (Mapping Toolbox), `trackOSPAMetric` (Sensor Fusion and Tracking Toolbox),
`pdist2`/`randsample` (Statistics Toolbox), `gobjects`, `interp1q` (MBSS).

## Docker (GNU Octave 8.4)

```bash
docker build --progress=plain -t osrr/aislab-sustech__acoustic-scene-mapping:demo .
docker run --rm --name osrr_iasm -v $PWD/out:/out osrr/aislab-sustech__acoustic-scene-mapping:demo      # offline demo + SSL check
docker run --rm --name osrr_iasm -e NRUNS=3 -e PAR=12 -e SSL_FILES=all -v $PWD/out:/out osrr/aislab-sustech__acoustic-scene-mapping:demo
docker run --rm --name osrr_iasm -e NFILES=10 -v $PWD/out:/out osrr/aislab-sustech__acoustic-scene-mapping:demo /asm/docker/run_online.sh II GCC-PHAT
```

- `docker/patch_sources.sh` copies `functions/`, `mbss_locate/` to `/work`, fixes the Windows paths with `sed`, and creates `ASM_offline_run.m` / `ASM_online_run.m` (arrangement/method/seed from env `ASM_ARR`, `ASM_SSL`, `ASM_SEED`; invisible figure saved to `ASM_FIG`; a `[asm] RESULT ...` line appended; online loop exits after `ASM_MAXFILES` files). Upstream files are never edited.
- `docker/shims/` — Octave implementations of `wrapToPi`, `readmatrix` (xlsx via octave-io `xlsread`, needs `unzip`), `writematrix` (CSV text), `gobjects`, `interp1q`, and `trackOSPAMetric` (OSPA with Hungarian assignment via the bundled `munkres.m`, Distance='posabserr').
- `docker/run_demo.sh` — runs `ASM_offline` for every config in `CONFIGS` x `NRUNS` seeds (`PAR` parallel Octave processes), prints mean OSPA vs the authors' 50-run means, then `docker/ssl_check.m` recomputes DoAs from `SSL_FILES` recordings with MBSS and compares them with the bundled DoA tables. PASS if every run finishes, mean OSPA <= reference + 0.15 m, and >= 80 % of recomputed DoAs are within 2 deg of the table.
- Octave pitfalls found: `arrangement == "I"` is true for `'II'` in Octave (char compare) -> patched to `strcmp` (otherwise arrangement II is scored against arrangement I's ground truth); `f(Name=value)` parses in Octave 8 but passes only the values (and assigns variables) -> the `trackOSPAMetric` shim accepts that positional form; `"k = "+num2str(k)` and `scatter(...,'b^','filled')` patched in the copies.
- Runtime: Octave executes the per-particle loop ~50x slower than MATLAB: one offline run takes ~20-22 min (4 in parallel by default); MVDR SSL ~35 s per recording, GCC-PHAT ~7 s.

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/aislab-sustech__acoustic-scene-mapping:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/aislab-sustech__acoustic-scene-mapping:demo osrr/aislab-sustech__acoustic-scene-mapping:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
