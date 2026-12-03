# SenseFi seed-collapse replication materials

The results directory contains analysis code, run-level scores, ordered predictions for the original 100 UT-HAR treatment–seed endpoints, initialization counts, NTU-Fi trajectories, and the original environment records. The GPU training environment and the CPU environment for statistical reanalysis are separate.

## Reproduce the reported statistics from saved records

Use Python 3.12 with NumPy 2.3.5. From this directory run:

    python results/SenseFi-S1-S3-statistical-revision/analyze.py

The command checks the input predictions against the endpoint counts, deduplicates reused cells, and regenerates the statistical CSVs. It replaces its generated CSVs in this extracted copy. input_manifest.csv records hashes of the analysis inputs. Mean differences and sample-SD differences are distinct outputs. The exact conditional binomial test is used for discordant collapse pairs. Resample whole seeds, keeping conditions and channels matched.

## Rebuild Figures 1 and 2

Install Pillow, then use:

    python figures.py results figures

## Experimental provenance

Upstream: https://github.com/xyanchen/WiFi-CSI-Sensing-Benchmark at 15fd872433a46935f1be706e57395d5c57181c6d. Obtain raw benchmark data through its README. For work with the training scripts, place a checkout at WiFi-CSI-Sensing-Benchmark alongside results and copy the supplied benchmark-overrides Python files into it. The original SenseFi MIT license accompanies the overrides. The stage protocols and archived scripts document the order, dependencies, checkpoints and data layout used in the experiments. Training used Python 3.10.22, PyTorch 2.14.1+cu126, CUDA 12.6 and an RTX 3080 Ti.

This archive reproduces the statistical tables from existing training runs without GPU retraining. The training scripts are supplied as provenance. Raw CSI arrays and trained checkpoints are obtained or generated separately. The experiment with gradient clipping on NTU-Fi was proposed as future work.

## Deeper residual backbones

The extension adds 40 full-budget training runs with 39,840 ordered predictions, as well as 400 initialization measurements. The two deeper models share the adapter initialized at a given seed. Counts across depths should be interpreted as matched measurements. Reproduce the per-seed table with Python 3 and the standard library from the package root.

    python results/SenseFi-deep-resnet-followup/deep_aggregate.py

The verifier checks model, seed, epoch, split sizes, label order, predicted class distributions, correct counts, collapse flags and test means. The following independent check verifies the initialization measurements against the ResNet18 record and checks the scale-only seed 3.

    python verify_followup.py

To retrain, use the pinned checkout and overrides described above. Copy the three training scripts (deep_train.py, deep_run.py, deep_scan.py) into a fresh results/SenseFi-deep-resnet-followup directory with the checkout alongside results. From the package root with the documented GPU environment activated, use:

    python results/SenseFi-deep-resnet-followup/deep_train.py
    python results/SenseFi-deep-resnet-followup/deep_scan.py WiFi-CSI-Sensing-Benchmark new_deep_scan.csv

The first command resumes from verified endpoints. The second requires a fresh output filename. The release includes epoch logs and final predictions for all 40 deeper-model runs. The environment transcript and the original diagnostic probe and log are under results/reviewer-followup. In archived logs the local home-directory prefix is represented as %USERPROFILE%.

## Licensing

Original software is available under the MIT license. Original measured outputs are available under CC BY 4.0. See LICENSE and DATA-LICENSE.txt, and the original copyright notice in benchmark-overrides/LICENSE. The raw datasets and model weights are distributed or generated separately.
