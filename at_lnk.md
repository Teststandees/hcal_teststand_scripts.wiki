# Overview
The [`at_lnk.py`](https://github.com/Teststandees/hcal_teststand_scripts/blob/development/at_lnk.py) [[acceptance test|Acceptance tests]] checks the error rate of the QIE card's [[data links|uHTR link]].

# Procedure
To run this [[acceptance test|Acceptance tests]], run
```
python at_lnk.py -t [teststand_name]
```
where `[teststand_name]` represents the name of the teststand as recorded in `teststands.txt` (the default is `904at`).

# Results
Each time you run the test, the following items are written to the `data/at_results/[unique_id]/at_lnk/yymmdd_hhmmss` directory:
* `yymmdd_hhmmss_lnk.png` - An image containing the following:
    * A histogram of each link's link pattern test error rate.
    * A histogram of each link's link error rate as read by the uHTR.
* `yymmdd_hhmmss_lnk.root` - A ROOT file containing the above histograms.