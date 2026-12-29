# Small business loans: predicting default and expected loss

When a bank approves a small business loan, how likely is it to be written off within 5 years, and how much money would be lost? This project answers that with 478,641 real loans from the US Small Business Administration (SBA) 7(a) programme, approved in fiscal years 2010 to 2019.

## Results

The models were trained on 2010-2015 loans, chosen on 2016 loans, and tested on 155,888 loans from 2017-2019.

| Model | Test AUC |
|---|---|
| Logistic regression | 0.71 |
| **Gradient boosting** | **0.74** |

| On the test loans | Predicted | Actual |
|---|---|---|
| Default rate | 3.6% | 4.3% |
| Loss | $723 million | $844 million |

- The riskiest tenth of loans failed 11.7% of the time, and the safest tenth 0.4%.
- **Data leakage found:** adding the loan term pushes validation AUC from 0.73 to 0.97. The term column seems to be changed after a loan gets into trouble, so it was left out.

## Notebooks

1. [Explore and prepare](notebooks/01_explore_and_prepare.ipynb): defining default, the loan term problem, first patterns
2. [Model and expected loss](notebooks/02_model_and_expected_loss.ipynb): training, testing on later years, losses in dollars, limits

## How to run

1. `pip install -r requirements.txt`
2. Download "FOIA - 7(a) (FY2010-FY2019)" from the [SBA dataset page](https://data.sba.gov/dataset/7a-504-foia) and save it in `data/` as `FOIA_7a_FY2010_FY2019_asof_260930.csv`. It is 255 MB, so it is not included. The SBA updates it every quarter, so a newer file can give slightly different numbers.
3. Run the notebooks in order.

## Next steps

- Compare default rates between states
- Measure the test AUC for 2017, 2018 and 2019 separately
- Find the risk level above which a loan is no longer worth making

## Credits

Data: US Small Business Administration, 7(a) & 504 FOIA dataset, as of 30 September 2026 (U.S. Government Works). The first version of the code was written with the help of Claude.
