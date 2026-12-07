# Used Car Auction Price Prediction

**Independent portfolio study | Regression | French government auctions**

[Open the executed notebook](./02_used_car_auction_price_prediction.ipynb) · [Download the standalone HTML report](./02_used_car_auction_price_prediction.html). On GitHub, choose **Download raw file**, then open the HTML in a browser. Select a Python row to expand the code.

## Executive summary

**Ridge reduced mean absolute error by 19.7%. The €6,000 review rule flagged 14.9% of lots against an assumed 20% capacity and missed 86 of 218 large errors.** The test covered 2,936 passenger-car lots sold in 57 October–December 2024 auctions. The rule flagged 438 estimates and caught 132 errors of at least €5,000.

| Final-quarter method | Mean absolute error | Median absolute error | 90th-percentile absolute error | Mean estimate minus bid |
|---|---:|---:|---:|---:|
| Comparable-car median | €2,720 | €1,675 | €5,040 | −€313 |
| Ridge | €2,183 | €1,387 | €4,399 | −€111 |

Use ridge as the starting estimate and send unrounded estimates of **€6,000 or more** for human review. Keep the comparable median visible. On 1,548 lots with a supported make, model and first-registration-year match, it averaged €1,667 of error versus €1,712 for ridge. Ridge’s larger advantage came on the 589 lots without supported make/model peers (€3,204 versus €4,867).

**High-value cars remain difficult to price.** Ridge underestimated the 65 cars that sold for at least €20,000 by €15,390 on average. Make, model and first-registration year leave mileage, condition and trim unobserved. The recorded bid identifies this weakness after the sale. Only the predicted bid triggers review.

## Study design

The target is the winning bid in euros before applicable fees for a sold passenger-car lot. Four conflicting lot IDs were excluded before splitting. Incomplete catalogue fields were allowed, leaving 9,794 eligible lots. Six rolling monthly tests on earlier auctions selected ridge and the review rule. Both locked methods then used all 6,858 January–September lots to estimate the final quarter. Each auction event stayed on one side of the split.

This tests later auction results. The extract supplies sale dates without bidding-open or catalogue-publication times. Pre-bidding performance, actual reviewer capacity and the effect of human review on prices remain unverified.

## Data and attribution

**Direction Nationale d’Interventions Domaniales (DNID)**, *Données de ventes - Année 2024*, updated **20 February 2026**. The dataset is available under France’s **Licence Ouverte / Open Licence 2.0**. `Prix adjudication` records the winning bid. The buyer may also owe fees or taxes. [Publisher and field list](https://www.data.gouv.fr/datasets/donnees-de-ventes-annee-2024) · [Official CSV](https://www.data.gouv.fr/api/1/datasets/r/76570370-c52e-46f1-80b0-76cb28058a47) · [Open Licence 2.0](https://www.data.gouv.fr/pages/legal/licences/etalab-2-0) · [Auction terms, article 13](https://encheres-domaine.gouv.fr/admin/media/documents/cgv.pdf)

## Reproduce the report

From this project folder, create a local environment. The saved run used Python 3.14.3 on macOS with Apple silicon. The requirements pin the analysis libraries and the HTML renderer.

```bash
python3.14 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

To repeat the analysis, download the official input to the ignored local data folder.

```bash
mkdir -p data
curl -fL 'https://www.data.gouv.fr/api/1/datasets/r/76570370-c52e-46f1-80b0-76cb28058a47' -o data/ventes_2024.csv
```

In VS Code, select the project’s `.venv` as the notebook kernel, restart it, run all cells and save. The notebook checks the CSV’s SHA-256 digest (`8031f3648d596f1e39373fc2a15e2f70564724f4b5cc39d146159533ac7403a1`), the fixed holdout membership and the original development predictions. The forest comparison uses seed 2024. The saved test results remain available without the CSV.

<details>
<summary>Rebuild the offline HTML from the saved notebook</summary>

Run this command from the project folder in the activated environment. It renders the saved cells, aggregate tables and PNG charts without fitting models or reading the CSV. It replaces the HTML file beside the notebook.

```bash
python - <<'PY'
from html import escape
from pathlib import Path

import nbformat
from markdown import markdown

path = Path("02_used_car_auction_price_prediction.ipynb")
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
        data = output.data
        if "image/png" in data:
            alt = escape(cell.metadata["chart_alt"], quote=True)
            parts.append(f'<figure><img alt="{alt}" src="data:image/png;base64,{data["image/png"]}"></figure>')
        else:
            table = data["text/html"]
            table = table[table.index("<table"):table.index("</table>") + len("</table>")]
            parts.append(f'<div class="table-wrap">{table}</div>')

style = """
*{box-sizing:border-box}body{margin:0;background:#f5f7f9;color:#162932;font:16px/1.6 system-ui,sans-serif}
main{max-width:1080px;margin:auto;padding:32px clamp(16px,4vw,40px) 64px}
h1,h2,h3{line-height:1.2}h1{border-top:5px solid #17675e;padding-top:.5em;font-size:clamp(2rem,5vw,3.1rem)}
h2{margin-top:1.8em;border-top:1px solid #cdd8df;padding-top:.65em}p{max-width:85ch}
.summary,nav,details,figure,.table-wrap{margin:1rem 0;border:1px solid #d8e1e5;border-radius:8px;background:white}
.summary,nav,figure{padding:12px 18px}.summary{background:#eaf4f2}.summary h2,nav h2{border:0;margin:0}
a,summary{color:#075e55}summary{cursor:pointer;font-weight:650;padding:.6em .9em}
pre,.table-wrap{overflow:auto}pre{margin:0;padding:1em;background:#eef3f5}code{font-size:.92em}
table{width:100%;border-collapse:collapse;font-size:.9rem}td,th{padding:.45em .65em;border-bottom:1px solid #e0e7ea;text-align:left}
th{background:#edf4f4}td{font-variant-numeric:tabular-nums}img{display:block;max-width:100%;height:auto;margin:auto}
:focus-visible{outline:3px solid #126c63}@media print{body{background:white}figure{break-inside:avoid}}
"""
head = """<!doctype html><html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta http-equiv="Content-Security-Policy" content="default-src 'none'; img-src data:; style-src 'unsafe-inline'">
<title>Used Car Auction Price Prediction</title>"""
report = head + f"<style>{style}</style></head><body><main>" + "\n".join(parts) + "</main></body></html>"
path.with_suffix(".html").write_text(report, encoding="utf-8")
PY
```

</details>
