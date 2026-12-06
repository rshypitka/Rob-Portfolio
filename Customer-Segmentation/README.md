# Customer Segmentation

**Unsupervised Learning | Customer Analytics | Marketing Experiment Design**

[Open the notebook with results](./01_customer_segmentation.ipynb) · [Download the HTML report](./01_customer_segmentation.html) (use GitHub’s Download button, then open the file in your browser)

## Executive summary

**Keep the rules for choosing which messages to test.** In a 458-customer holdout, K-means grouped 95 recent and 105 less-recent buyers together in its higher-purchasing cluster. The rules separate those buyers while keeping the definitions easy to explain. When the rule cutoffs were recalculated across 30 development subsets, the median reassignment rate on omitted profiles was 1.66%.

Test early access against the usual message for recent established buyers. For less-recent established buyers, test a return reminder against the usual message before offering a discount. Randomize within each group. This analysis uses one customer snapshot; it does not measure campaign lift or whether the groups persist over time.

## How to reproduce

1. Download and unzip [Customer Personality Analysis](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis) from Kaggle, where it is listed as CC0. Place its tab-separated `marketing_campaign.csv` next to the notebook. The file and course materials are not part of this repository.
2. From the `Customer-Segmentation` folder, create an environment and install the versions used for the saved run:

   ```bash
   python3.14 -m venv .venv
   source .venv/bin/activate
   python -m pip install -r requirements.txt
   ```

3. Open the folder in VS Code, select `.venv` as the notebook kernel, and choose **Run All**. The saved run used Python 3.14.3 and seed 42 for the split. GitHub renders the saved tables and charts without any setup.

The notebook excludes two constant bookkeeping columns from the downloaded file, leaving 2,240 rows and 27 columns for the audit. Customer IDs are used only to check uniqueness. Campaign responses are excluded from modeling. The public file reproduces the aggregate tables from the local analysis.
