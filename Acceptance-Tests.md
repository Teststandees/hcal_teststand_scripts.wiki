# Introduction
The acceptance tests are a set of tests which will be run on each QIE card in order to validate it for use in the HF subdetector. You can view the full set of the tests on [`hcalts` > `Setup`](http://hcalts.cern.ch/cgi-bin/ePortage/testSetup.py). Five of these tests are python scripts which will be run on boards that have passed the more basic tests. These five script tests are described below.

## The acceptance test scripts
A list of the acceptance test scripts, displaying the associated [database name](http://hcalts.cern.ch/cgi-bin/ePortage/testSetup.py):

1. [`at_ped.py`](https://github.com/Teststandees/hcal_teststand_scripts/wiki/at_ped): "raw ped"
1. [`at_reg.py`](https://github.com/Teststandees/hcal_teststand_scripts/wiki/at_reg): "register test"
1. [`at_lnk.py`](https://github.com/Teststandees/hcal_teststand_scripts/wiki/at_lnk): "link pattern"
1. [`at_cid.py`](https://github.com/Teststandees/hcal_teststand_scripts/wiki/at_cid): "cap ID rotation"
1. [`at_ici.py`](https://github.com/Teststandees/hcal_teststand_scripts/wiki/at_ici): "Internal Q Inj."

# Procedure
## Overview
For each QIE card, the acceptance test results will be entered into the [appropriate entry](http://hcalts.cern.ch/cgi-bin/ePortage/summary.py), identified by the QIE card's serial number. There is a [bijection](https://en.wikipedia.org/wiki/Bijection) between the card's serial number and unique ID.

## Steps
1. Perform the test.
1. Click the name of the test you just ran in the [entry of the card you're testing](http://hcalts.cern.ch/cgi-bin/ePortage/summary.py).
1. Select the correct `Tester` name.
1. Check `Successful?` you think the test was successful. If you think it was a failure, don't check this box.
1. Enter a comment about why you think the test was a success or failure.
1. In `Attachment 1`, upload the `png` image you used to determine the success of the test.
1. In `Attachment 2`, upload the associated `root` file.
1. Click `Add Test`.