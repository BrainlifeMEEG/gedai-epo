<h1 align="center">GEDAI EEG denoising (epochs)</h1>

<p align="center">
  Denoises the EEG channels of epoched data with GEDAI 0.4.2, an unsupervised leadfield-filtering method with automatic SENSAI thresholds, and outputs denoised epochs, the removed noise and a QC report.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.960"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.960-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-PolyForm_Noncommercial_1.0.0-lightgrey.svg" alt="License"></a>
</p>

> **Licence / patent notice.** This app wraps
> [GEDAI](https://github.com/neurotuning/gedai), which is licensed under the
> **PolyForm Noncommercial License 1.0.0** and whose core algorithm is
> **patent pending**. The app as a whole may be used for **non-commercial
> purposes only** (research, education, evaluation). Commercial or proprietary
> use requires a separate licence (including a patent grant) from the GEDAI
> authors (tomas.ros@unige.ch). See `license.txt`.

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Denoises the EEG channels of epoched data with GEDAI 0.4.2, an unsupervised leadfield-filtering method with automatic SENSAI thresholds, and outputs denoised epochs, the removed noise and a QC report.**

Fits GEDAI on the EEG channels of an epochs `.fif` file: it contrasts the covariance of each epoch with a template-leadfield reference covariance (`Gedai.fit_epochs` in `broadband` mode, `MultibandGedai.fit_epochs` in `multiband` mode), projects out the non-brain components selected by the SENSAI criterion and applies the result with `transform_epochs`. Non-EEG channels pass through unchanged (with `output` set to `recombine`) and the denoised EEG is average-referenced. It writes the denoised epochs, the removed noise (EEG channels only), QC figures, an HTML report and a `product.json` with the fit summary. Use it for automated artifact removal in epoched EEG without manual ICA review. The EEG channels need standard 10-05 names, stored positions or a `montage`, and the epochs should be high-pass filtered. GEDAI is licensed for non-commercial use only (see the notice above).

| | |
|---|---|
| **Inputs** | `neuro/meeg/mne/epochs` |
| **Outputs** | `neuro/meeg/mne/epochs` (tag `gedai`) · `neuro/meeg/mne/epochs` (tags `gedai`, `noise`) · `generic/image/png` · `report/html` |
| **Container** | `brainlifemeeg/mne-fsaverage:1.12.1` |
| **Resources** | 8 CPUs · 24 GB memory · 2 h walltime |
| **Requires** | `pip install gedai==0.4.2` at run time |
| **Run it** | [doi.org/10.25663/brainlife.app.960](https://doi.org/10.25663/brainlife.app.960) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `epo` | `neuro/meeg/mne/epochs` | yes | MNE epochs `.fif` file containing EEG channels. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meeg/mne/epochs` (tag `gedai`) | Denoised epochs (`meg-epo.fif`). |
| `out_noise` | `neuro/meeg/mne/epochs` (tags `gedai`, `noise`) | The signal GEDAI removed, EEG channels only (`meg-epo.fif`). |
| `out_figs` | `generic/image/png` | QC figures: `plot_fit_NN.png`, `evoked_gfp.png`, `psd_overlay.png` and `enova_topo.png`. |
| `out_report` | `report/html` | HTML QC report (`report.html`). |

<details>
<summary><b>Parameters</b> (12)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `mode` | enum | `broadband` | GEDAI variant for epochs: `broadband` (single pass) or `multiband` (per wavelet band). |
| `l_freq` | number | `null` | High-pass frequency (Hz, > 0) applied before fitting. Blank or `null`: no filtering (a warning is written if the epochs look unfiltered). |
| `noise_multiplier` | number or string | `3.0` | SENSAI noise weighting; higher keeps more brain signal. A number > 0, or a preset: `auto`, `default`, `standard` (3.0); `auto+`, `aggressive`, `more` (1.5); `auto-`, `conservative`, `less` (6.0). |
| `sensai_method` | enum | `optimize` | SENSAI threshold search strategy: `optimize` or `gridsearch`. |
| `broadband_pass` | boolean | `true` | `multiband` only: run an initial broadband GEDAI pass before the per-band decomposition. |
| `wavelet_low_cutoff` | number or string | `auto` | `multiband` only: wavelet bands below this frequency (Hz) are zeroed. `auto` uses the data high-pass (at least 0.5 Hz); blank or `null` passes `None` to GEDAI (no band zeroed). |
| `add_reference_channel` | string | `null` | Name of a flat reference channel to add before fitting (preserves rank for non-average references). Kept in the output. |
| `montage` | string | `null` | Name of an MNE built-in montage to attach before fitting (e.g. `standard_1005`, `GSN-HydroCel-257`). Needed when channel names are non-standard and no positions are stored. |
| `montage_handling` | enum | `auto` | How GEDAI's reference covariance is built: `auto`, `leadfield`, `forward`, `channel_positions` or `drop_unmatched`. |
| `interpolate_bads` | boolean | `false` | Interpolate channels marked bad before fitting. |
| `output` | enum | `recombine` | `recombine` writes a full copy of the input with the EEG replaced by the denoised signal; `eeg_only` writes only the denoised EEG channels. |
| `n_jobs` | number | `8` | Number of parallel jobs (integer >= 1); match the allocated CPUs. |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

Open the App at [doi.org/10.25663/brainlife.app.960](https://doi.org/10.25663/brainlife.app.960), select the epochs (`epo`, `neuro/meeg/mne/epochs`) from your project, set the parameters and press **Execute**. The denoised epochs (`out_dir/meg-epo.fif`) and the removed noise (`out_noise/meg-epo.fif`) are saved to your project as `neuro/meeg/mne/epochs` datasets. The QC figures, `report.html` and `product.json` are written by the task alongside them.

### Locally

You need [Singularity/Apptainer](https://apptainer.org/) (the App runs in `brainlifemeeg/mne-fsaverage:1.12.1`) and network access, because `main` installs `gedai==0.4.2` from PyPI inside the container at run time.

1. Clone this repository with its submodule:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/gedai-epo.git
   cd gedai-epo
   ```

2. Create `config.json` with the path to the input and the parameters (blank or `null` for the optional ones you do not need):

   ```json
   {
       "epo": "/path/to/sub-01_task-example_epo.fif",
       "mode": "broadband",
       "l_freq": null,
       "noise_multiplier": 3.0,
       "sensai_method": "optimize",
       "broadband_pass": true,
       "wavelet_low_cutoff": "auto",
       "add_reference_channel": null,
       "montage": null,
       "montage_handling": "auto",
       "interpolate_bads": false,
       "output": "recombine",
       "n_jobs": 8
   }
   ```

3. Run `./main`.

## Configuration Parameters

| key | type | default | description |
|---|---|---|---|
| `epo` | string | required | Path to the input MNE epochs `.fif` file; it must contain EEG channels (see Inputs). |
| `mode` | enum | `broadband` | GEDAI variant. `broadband`: single pass (robust for any epoch length). `multiband`: per wavelet band; needs epochs long enough for several wavelet levels (roughly a few seconds; if the fit fails, the error is reported in `product.json`, with a hint to use `broadband` or longer epochs when the failure looks like a wavelet-level problem). `adaptive` is not available for epochs and is rejected: use the `gedai` app on continuous data. |
| `l_freq` | number | `null` | High-pass frequency (Hz, > 0) applied before fitting. Blank or `null`: no filtering (a warning is written if the epochs look unfiltered). |
| `noise_multiplier` | number or string | `3.0` | SENSAI noise weighting; higher keeps more brain signal. A number > 0, or a preset: `auto`, `default`, `standard` (3.0); `auto+`, `aggressive`, `more` (1.5); `auto-`, `conservative`, `less` (6.0). Blank or `null`: 3.0. |
| `sensai_method` | enum | `optimize` | SENSAI threshold search strategy: `optimize` (bounded scalar optimisation) or `gridsearch` (discrete grid of thresholds). |
| `broadband_pass` | boolean | `true` | `multiband` only: run an initial broadband GEDAI pass before the per-band decomposition. |
| `wavelet_low_cutoff` | number or string | `auto` | `multiband` only: wavelet bands below this frequency (Hz) are zeroed. `auto` uses the data high-pass (at least 0.5 Hz). Blank or `null` passes `None` to GEDAI, i.e. no band is zeroed. |
| `add_reference_channel` | string | `null` | Name of a flat reference channel to add before fitting (preserves rank when the acquisition reference is not average). Kept in the output. |
| `montage` | string | `null` | Name of an MNE built-in montage to attach before fitting (e.g. `standard_1005`, `GSN-HydroCel-257`); an unknown name is rejected. |
| `montage_handling` | enum | `auto` | How GEDAI's reference covariance is built when some EEG channel names are not in the bundled 10-05 leadfield (if every name matches, the leadfield is always used). `auto`: if every channel has a position, an fsaverage template forward solution (about 35 s extra); otherwise the matched subset (leadfield) or the positioned subset (forward). `forward`: fsaverage forward solution on the positioned channels. `channel_positions`: fast distance-based covariance on the positioned channels (lower fidelity, tends to over-clean). `leadfield` and `drop_unmatched`: keep only the channels matched to the 10-05 leadfield. |
| `interpolate_bads` | boolean | `false` | Interpolate channels marked bad before fitting. When `false`, bad channels stay in the fit. |
| `output` | enum | `recombine` | `recombine`: full copy of the input with the EEG replaced by the denoised signal. `eeg_only`: only the denoised EEG channels. |
| `n_jobs` | number | `8` | Number of parallel jobs (integer >= 1). Blank or `null`: 8. |

## Local Testing

```bash
# Edit config.json to point "epo" at a real epochs .fif file, then:
pip install 'gedai==0.4.2'
# Outside the brainlifemeeg/mne-fsaverage image, a montage that needs the fsaverage
# template falls back to mne.datasets.fetch_fsaverage() when SUBJECTS_DIR has none.
python main.py
```

## Technical Details

GEDAI ("Generalized Eigenvalue De-Artifacting Instrument") is an **unsupervised** EEG denoising method based on **leadfield filtering**. It contrasts the covariance of each epoch with a physics-based reference covariance derived from a template head model / leadfield (bundled with GEDAI, a ~343-electrode 10-05 montage). A generalized eigendecomposition keeps the components aligned with the brain subspace and projects out the rest. The rejection threshold is selected automatically by GEDAI's **SENSAI** criterion: no manual component review, no training data, no per-subject MRI or forward model.

This app runs GEDAI on the **EEG channels** of an MNE epochs `.fif` file. Non-EEG channels (MEG, EOG, ECG, ...) are passed through untouched. For continuous data, use the **`gedai`** app.

GEDAI applies an **average reference** internally, so the denoised EEG output is average-referenced; the removed-noise output is the difference between that average-referenced GEDAI input (after any pre-filtering or interpolation) and the denoised EEG, so the two outputs add back up to the GEDAI input. In `multiband` mode an epoch with an odd number of samples loses its last sample, because the wavelet stage needs an even length.

## Limitations

- **EEG only.** MEG channels are passed through unchanged.
- Needs standard 10-05 channel names **or** channel positions **or** a `montage`. EEG channels with neither a 10-05 name nor a position are left out of the fit and are not denoised (kept unchanged with `output` set to `recombine`, absent with `eeg_only`).
- `mode: adaptive` is not available; use `gedai` on continuous data.
- The denoised EEG output is average-referenced.

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- GEDAI EEG denoising (epochs). brainlife.io App. [doi:10.25663/brainlife.app.960](https://doi.org/10.25663/brainlife.app.960)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Ros T, Ferat V, Huang Y, Colangelo C, Kia SM, Wolfers T, Vulliemoz S, Michela A. Return of the GEDAI: Unsupervised EEG Denoising based on Leadfield Filtering. *bioRxiv* (2025). [doi:10.1101/2025.10.04.680449](https://doi.org/10.1101/2025.10.04.680449)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Maximilien Chaumon (https://github.com/dnacombo)
- GEDAI algorithm: T. Ros, V. Ferat et al. (https://github.com/neurotuning/gedai)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. This App wraps [GEDAI](https://github.com/neurotuning/gedai), which is licensed under the PolyForm Noncommercial License 1.0.0 and whose core algorithm is patent pending, so the App as a whole may be used for non-commercial purposes only; see [license.txt](license.txt).
