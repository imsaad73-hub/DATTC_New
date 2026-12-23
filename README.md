# DATTC-H: hybrid indicator–evidence trust with evidence-aware forgiveness for RPL networks

Code and data for the article *Hybrid indicator–evidence trust with evidence-aware forgiveness for RPL networks under concurrent routing attacks* (Al-Rousan, Almourish, Alhejoj, Darwish and Mamdouh). Everything runs in one ns-3.43 program, `scratch/dattc/dattc-sim.cc`, over the IEEE 802.15.4 LR-WPAN model with an RPL-style DODAG.

Contents:
- `scratch/dattc/dattc-sim.cc` — simulator: RPL-style routing, watchdog, seven attacker models, DATTC, DATTC-H and all baselines.
- `ns3-lrwpan-checkinterference.patch` — one-line null-pointer guard for ns-3.43 LR-WPAN.
- `scripts/run_campaign.sh`, `scripts/jobs_all.txt` — every one of the 1,805 runs (1,340 earlier runs, 40 calibration runs on seeds 31–40, 425 DATTC-H runs).
- `CALIBRATION_RULE.txt` — the threshold-selection rule, written before the calibration runs.
- `results/dattc_v5_runs_all.csv` — one row per run, with an `exp` column; `results/score_metrics_v5.csv` — per-run AUC, per-attack AUC and TPR at FPR = 0.10; `results/tables_v5.json` — the manuscript tables.
- `raw/per_run_timeseries_and_scores.zip` — 10-s time series (run 1 of each setting) and per-node detection scores (main experiment).
- `analysis/v5_load.py` — loads the runs and defines the confidence-interval and paired-test helpers; `analysis/dattc_v5_analysis.ipynb` — the analysis cells, with their recorded output, that produced the tables and figures.

## Build
```bash
git clone --depth 1 --branch ns-3.43 https://github.com/nsnam/ns-3-dev-git ns-3.43   # or the official tarball
cd ns-3.43
patch -p1 < ns3-lrwpan-checkinterference.patch     # null-pointer guard; ns-3.43 crashes ~1 in 12 runs without it
mkdir -p scratch/dattc && cp <this folder>/scratch/dattc/dattc-sim.cc scratch/dattc/
./ns3 configure -d optimized --enable-modules="lr-wpan;mobility;propagation;spectrum;network;core;stats;antenna" \
      --disable-examples --disable-tests --disable-python
./ns3 build
```

## One run
```bash
export LD_LIBRARY_PATH=$PWD/build/lib
build/scratch/dattc/ns3.43-dattc-sim-optimized --simTime=600 --pktInterval=10 --loopDetect=1 \
    --nodes=50 --scheme=dattc --run=1 --out=out.csv --ts=ts.csv --scores=scores.csv
```
Options: `--nodes --malicious --scheme (rpl|strust|beta|qrt|dattc|abA|abB|abC|hyb) --attack (all|ddos|sybil|mitm|bh|sf|none)
--mobility (rwp|rpgm|static) --minSpeed --maxSpeed --simTime --pktInterval --run --out --ts --scores --isolate (1|0)
--loopDetect (1|0) --ddosRate --area --onoff (s, 0 = off) --badmouth (1|0) --alphaDecay (1|0) --forgive (1|0) --forgiveHalf (s) --hybThr --gate (1|0)`.
DATTC-H as in the article: `--scheme=hyb --forgive=1 --hybThr=0.3`.
Program defaults are 1 packet/s and 300 s; the manuscript uses `--simTime=600 --pktInterval=10 --loopDetect=1`.

One row per run is appended to `--out`. Columns include PDR, latency, energy, lifetime, overhead, detection
metrics (accuracy, TPR, FPR, precision, F1, per-attack recall, convergence), observer-level counts
(obs_tp/fn/fp/tn), and per-packet first loss causes as counts of legitimate packets:
l_noparent, l_queue, l_mac, l_attack, l_isolation, l_hop, l_corrupt, l_loop, l_unknown (each undelivered packet is
counted once, at its first loss event). `--ts` writes a 10-s time series (windowed PDR, TPR, FPR, mean |ΔQ|, ε) and
a Q-table summary; `--scores` writes, every 10 s, each node's mean trust held by honest neighbours (for ROC/AUC).

## Full campaign (1,805 runs)
```bash
bash scripts/run_campaign.sh scripts/jobs_all.txt 16
```
Each line of `jobs_all.txt` is `EXPERIMENT SEED ARGS...`. Test seeds are 1–30; the `calib` lines use seeds 31–40 and are used only to choose the DATTC-H threshold. Lines with `--simTime=3600` are the hour-long runs. On one core, a 50-node 600 s run takes under a minute, a 200-node run several minutes. Completed runs are skipped, so the script can be restarted.

To reproduce the tables, load the runs with `analysis/v5_load.py` (it reads `results/parts/` if you re-ran the campaign, otherwise `results/dattc_v5_runs_all.csv`); the notebook shows each computation. In the data, `scheme2` is the scheme with `F` appended when forgiveness is on: `hybF` is DATTC-H, `hyb` the hybrid without forgiveness, `dattcF` and `abAF` DATTC and variant A with forgiveness, `dattcAD` DATTC with decaying learning rate, `dattcNI` DATTC without isolation.

## Model
- Routing: RPL-style DODAG implemented here (ns-3 has no RPL): DIO every 8 ± 1 s, rank = parent rank + 256·ETX
  (MRHOF-like), MinHopRankIncrease 256, neighbour timeout 30 s, single root at the centre.
  Datapath loop detection (RFC 6550 §11.2, `--loopDetect=1`, used in every reported run): each data frame carries the
  sender's rank; a receiver whose rank is not lower drops it as a loop and re-selects its parent.
- PHY/MAC: ns-3 LR-WPAN, 2.4 GHz O-QPSK 250 kb/s, CSMA/CA, 3 retries, ACKs; log-distance loss (exponent 3,
  41.6 dB at 1 m) so that −5 dBm reaches ≈100 m at the −106.6 dBm sensitivity.
- Traffic: the campaign uses 1 packet / 10 s per node (--pktInterval=10) and 600 s runs (--simTime=600); attacks from t = 50 s. Program defaults are 1 packet/s and 300 s (heavy-load check).
- Attacks (α split equally across five types): DDoS 10 extra packets/s routed upward; Sybil a new forged identity
  every 5 s, advertising an attractive rank (last three kept alive); MITM alters 30% of forwarded payloads;
  blackhole advertises rank 512 and drops all; selective forwarding drops 50%.
- Watchdog: a node checks only frames its next hop has ACKed, by overhearing the forward within 2 s (MAC sniffer).
- Trust: Eq. 1 with available terms re-weighted; ACK = MAC-ACK ratio (called PDR in the code), FC = overheard forwards/expected, TA from
  forwarding delay; indirect trust from TREC broadcasts every 10 s (up to 8 entries); Eq. 7–8 with β = 0.7,
  λd = 0.1, γT = 0.8.
- Indicators: DDoS (unique originated packets/s > 3·mean and > 3 /s), Sybil (new identity, no data, same LQI as
  another identity), MITM (payload hash mismatch on > 20% of ≥ 5 checks), blackhole (FC < 0.3 and rank below the
  neighbourhood mean), selective forwarding (0.3 < FC < 0.7 and Bernoulli variance > 0.15).
  Any firing indicator halves the trust; θtrust = 0.3 (0.5 for strust and beta).
- Beta reputation baseline (`--scheme=beta`, Jøsang & Ismail 2002): r += 1 per overheard intact forward,
  s += 1 per expired watchdog expectation or payload-hash mismatch, both × 0.95 per second; T = (r+1)/(r+s+2);
  threshold 0.5; same exclusion and isolation as DATTC.
- DATTC-H (`--scheme=hyb --forgive=1 --hybThr=0.3`): DATTC trust and indicators without Q-learning or power control (as abA), with the blackhole and
  selective-forwarding indicators replaced by beta evidence; trust = min(T, 0.6·T_beta), threshold θ_H (`--hybThr`).
- Evidence-aware forgiveness (`--forgive=1`, half-life `--forgiveHalf=30` s): in each 1 s slot with no fresh evidence
  (no frame sent to the neighbour and fewer than two forwarding expectations) direct trust relaxes towards 0.5:
  tDir ← 0.5 + (tDir − 0.5)·exp(−ln2/half-life). Works for dattc and abA too.
- `--gate=1` (expire watchdog expectations for neighbours not heard for 10 s) is an option that we tried in a pilot; it did not help and no reported run uses it.
- On-off attackers (`--onoff=30`): attack for 30 s, behave honestly for 30 s, repeat. Bad-mouthing (`--badmouth=1`):
  every 10 s each attacker broadcasts recommendations of 0 for honest and 255 (1.0) for malicious neighbours.
- Decaying learning rate (`--alphaDecay=1`): alpha(t) = max(0.01, 0.1·exp(-t/1000)).
- Mitigation: a flagged node is pruned as a parent, and its self-originated traffic is not relayed (first-hop isolation).
- Q-learning: decision every 2 s; state = trust bins of the top-2 candidates × ACK-ratio bin × delay bin × anomaly
  flag (216 states); actions = top-K (K = 4) parent × Tx power {−5, −3, 0} dBm (12, or 4 at fixed power);
  reward 0.5·r_sec + 0.3·r_QoS + 0.2·r_en with r_sec = 1 − anomaly(parent) − 0.5·[T(parent) < 0.5] (no labels);
  ε(t) = max(0.05, 0.3·e^(−0.001 t)); α = 0.1, γ = 0.9.
- Energy: PHY state residency × CC2420 currents (Rx 19.7 mA, Tx 14.0/15.2/17.4 mA, idle 0.426 mA, 3 V).
  Lifetime = projected first-node death on 2 × AA (28,080 J) at the measured peak node power.
- Detection evaluation (ground truth used only here): every 10 s from t = 60 s, a node counts as flagged when the
  majority of honest neighbours holding recent evidence on it have trust < θ; for a Sybil node, any of its identities.

## Licence and citation
MIT licence (see `LICENSE`). Please cite the article and this repository (`CITATION.cff`).

The simulation and analysis code was written with the help of Claude (Anthropic); the authors checked it and take responsibility for it.
