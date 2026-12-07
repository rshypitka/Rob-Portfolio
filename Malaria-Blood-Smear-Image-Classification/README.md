# Malaria Blood-Smear Image Classification

**95.49% sensitivity and 88.95% specificity.** Frozen ResNet-18 fell below the 90% specificity target at its locked 0.30 cutoff. Compared with the color histogram, it missed **171 fewer parasitized cells** and produced **122 more false positives** on 4,657 cells from 40 held-out patients.

[Executed notebook](./03_malaria_blood_smear_image_classification.ipynb) · [Standalone HTML report](./03_malaria_blood_smear_image_classification.html). On GitHub, download the raw HTML and open it locally. Select a Python row to expand the code.

## 1. Holdout decision

| Locked classifier | Sensitivity (1,905 parasitized cells) | Specificity (2,752 uninfected cells) | Missed parasitized cells | False positives |
|---|---:|---:|---:|---:|
| Frozen ResNet-18 + logistic, ≥ 0.30 | 95.49% | 88.95% | 86 | 304 |
| Color histogram + logistic, ≥ 0.34 | 86.51% | 93.39% | 257 | 182 |

ResNet detected 1,819 / 1,905 parasitized cells and cleared 2,448 / 2,752 uninfected cells. Its 95% intervals were **93.76% to 96.97%** for sensitivity and **85.38% to 92.06%** for specificity. The observed specificity missed the target by 1.05 points. Intervals use 10,000 percentile bootstrap draws of 40 whole mapped patients with replacement, seed 42, keeping each patient’s cells together.

Keep ResNet as the educational reference when the priority is detecting more parasitized cells. The histogram raised fewer false alerts. Five patients contributed 60 of the 86 ResNet misses (69.8%) and 54.1% of positive cells. These are results for segmented cells from one collection. Patient diagnosis, whole-slide screening and performance at other sites remain untested.

## 2. Labels, leakage and model selection

- **Labels.** The original audit matched all 27,558 course crops byte-for-byte to NLM. Course-folder labels disagreed with NLM on 1,397 crops. Every fit and evaluation used NLM’s labels. The private folder assignments are documented as historical aggregates.
- **Leakage.** All 44 mapped patients and all 321 inferred parent-image stems in the supplied test folder also appeared in training. The study instead reserved 40 whole patients and used 160 for development. No mapped patient, inferred parent image or exact duplicate crosses the fixed split. Physical slide identities could not be checked independently.
- **Selection.** A training-fold majority baseline, color-histogram logistic regression and logistic regression on frozen ResNet-18 embeddings shared the same five patient-grouped development folds. Development scores selected the unrounded cutoffs using an educational 90% specificity floor. Both heads were refitted on all 22,901 development cells before the single final test.

## 3. Sources and reuse

**Cell data.** Credit the Lister Hill National Center for Biomedical Communications, U.S. National Library of Medicine (NLM), NIH, and Rajaraman et al. (2018), *Pre-trained convolutional neural networks as feature extractors toward improved malaria parasite detection in thin blood smear images*, PeerJ 6:e4568. The study uses the segmented single-cell collection from Chittagong Medical College Hospital, Bangladesh. The NLM datasheet also lists a separate 193-patient full-smear release. [Original study](https://doi.org/10.7717/peerj.4568) · [NLM datasheet](https://lhncbc.nlm.nih.gov/LHC-research/LHC-projects/image-processing/malaria-datasheet.html) · [NLM mapping explanation](https://www.lhncbc.nlm.nih.gov/LHC-downloads/mobile-app.html)

**Download and redistribution.** NLM provides public downloads without a signed agreement. Its terms require conspicuous attribution, prohibit implied endorsement and address third-party rights. Redistributors must keep data current or disclose that their version may be outdated or inaccurate. This independent educational analysis describes the pinned snapshot identified in the notebook. NLM has not endorsed it. I found no collection-specific license in the archive or the NLM listing that grants redistribution of these crops or patient mappings. The article’s public-domain dedication covers the article. Obtain the inputs directly from NLM for local analysis. [NLM file index](https://data.lhncbc.nlm.nih.gov/public/Malaria/index.html) · [NLM download and copyright terms](https://www.nlm.nih.gov/databases/download.html)

**Pretrained weights.** Credit the TorchVision maintainers and contributors for `ResNet18_Weights.IMAGENET1K_V1` trained on ImageNet-1K, and He, Zhang, Ren and Sun for the ResNet architecture. The locked environment used TorchVision 0.29.2 and PyTorch 2.15.0. The study uses whole-crop padding and the checkpoint’s channel normalization. TorchVision’s BSD-3-Clause license covers its software. Its pretrained-model notice directs users to check any terms inherited from the training data. ImageNet’s own access terms concern its database. I found no separate grant to redistribute this specific checkpoint. The report links to the upstream copy. [TorchVision model](https://docs.pytorch.org/vision/stable/models/generated/torchvision.models.resnet18.html) · [ResNet paper](https://arxiv.org/abs/1512.03385) · [TorchVision pretrained model terms](https://github.com/pytorch/vision#pre-trained-model-license) · [ImageNet access terms](https://www.image-net.org/download.php)

## 4. Reproduction

The saved notebook and offline HTML can be reviewed without any data or model downloads. For local reproduction, start in this folder with Python 3.14.3. The original run used Apple silicon and the MPS backend.

```bash
python3.14 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
mkdir -p data/weights
```

Save the following upstream files at their indicated relative paths. The notebook verifies SHA-256 before use.

| Local destination | Official download |
|---|---|
| `data/cell_images.zip` | [NLM single-cell archive](https://data.lhncbc.nlm.nih.gov/public/Malaria/cell_images.zip) |
| `data/patientid_cellmapping_parasitized.csv` | [NLM parasitized mapping](https://data.lhncbc.nlm.nih.gov/public/Malaria/patientid_cellmapping_parasitized.csv) |
| `data/patientid_cellmapping_uninfected.csv` | [NLM uninfected mapping](https://data.lhncbc.nlm.nih.gov/public/Malaria/patientid_cellmapping_uninfected.csv) |
| `data/weights/resnet18-f37072fd.pth` | [PyTorch checkpoint](https://download.pytorch.org/models/resnet18-f37072fd.pth) |

Select the local environment as the notebook kernel in VS Code. Sections 1–13 reproduce the public-data audit, development comparison and four membership checksums. The course-folder label and leakage findings require the original private packaging to recompute. Section 14 contains the final scoring code and section 15 the whole-patient interval calculation. Their saved outputs are from the original locked evaluation. Review preparation reran through section 13 and verified the final outputs against that evaluation without scoring the holdout again.

<details>
<summary>Rebuild the standalone HTML from the saved outputs</summary>

Run this from the project folder in the local environment. It renders the saved aggregate tables and expandable Python without opening any inputs or fitting a model.

```bash
python - <<'PY'
from pathlib import Path
from html import escape

import nbformat
from markdown import markdown

path = Path("03_malaria_blood_smear_image_classification.ipynb")
book = nbformat.read(path, as_version=4)
parts = []
for cell in book.cells:
    if cell.cell_type == "markdown":
        body = markdown(cell.source, extensions=["tables"])
        if cell.source.startswith("## Executive Summary"):
            body = f'<section class="summary">{body}</section>'
        elif cell.source.startswith("## Contents"):
            body = f'<nav aria-label="Contents">{body}</nav>'
        parts.append(body)
        continue
    parts.append(f"<details><summary>Python · Cell {cell.execution_count}</summary>"
                 f"<pre><code>{escape(cell.source)}</code></pre></details>")
    for output in cell.outputs:
        table = output.data["text/html"]
        table = table[table.index("<table"):table.index("</table>") + len("</table>")]
        parts.append(f'<div class="table-wrap">{table}</div>')

style = """
*{box-sizing:border-box}body{margin:0;background:#f5f7f9;color:#162932;font:16px/1.6 system-ui,sans-serif}
main{max-width:1080px;margin:auto;padding:32px clamp(16px,4vw,40px) 64px}
h1,h2,h3{line-height:1.2}h1{border-top:5px solid #17675e;padding-top:.5em;font-size:clamp(2rem,5vw,3.1rem)}
h2{margin-top:1.8em;border-top:1px solid #cdd8df;padding-top:.65em}
p{max-width:85ch}.summary,nav,details,.table-wrap{margin:1rem 0;border:1px solid #d8e1e5;border-radius:8px;background:white}
.summary,nav{padding:12px 18px}.summary{background:#eaf4f2}.summary h2,nav h2{border:0;margin:0}
a,p code{overflow-wrap:anywhere}a,summary{color:#075e55}summary{cursor:pointer;font-weight:650;padding:.6em .9em}
pre,.table-wrap{overflow:auto}pre{margin:0;padding:1em;background:#eef3f5}code{font-size:.92em}
table{width:100%;border-collapse:collapse;font-size:.9rem}td,th{padding:.45em .65em;border-bottom:1px solid #e0e7ea;text-align:left}
th{background:#edf4f4}td{font-variant-numeric:tabular-nums}meter{width:min(10em,20vw);accent-color:#17675e}
:focus-visible{outline:3px solid #126c63}@media print{body{background:white}.table-wrap{break-inside:avoid}}
"""
head = """<!doctype html><html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta http-equiv="Content-Security-Policy" content="default-src 'none'; style-src 'unsafe-inline'">
<title>Malaria Blood-Smear Image Classification</title>"""
report = head + f"<style>{style}</style></head><body><main>" + "\n".join(parts) + "</main></body></html>"
path.with_suffix(".html").write_text(report, encoding="utf-8")
PY
```

</details>
