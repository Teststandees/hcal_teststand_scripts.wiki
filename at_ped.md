# Overview
The [`at_ped.py`](https://github.com/Teststandees/hcal_teststand_scripts) [[acceptance test|Acceptance tests]] verifies that the QIE card of interest has a reasonable pedestal distribution for each [[CID]] of each [[QIE chip|QIE]].

# Procedure
To run this [[acceptance test|Acceptance tests]], run
```
python at_ped.py -q [unique_id]
```
where `[unique_id]` represents the unique ID of the QIE card you're running the test on.