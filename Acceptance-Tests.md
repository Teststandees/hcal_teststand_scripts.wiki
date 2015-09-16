# Introduction
The acceptance tests are a set of tests which will be run on each QIE card in order to validate it for use in the HF subdetector. You can view the full set of the tests on [`hcalts` > `Setup`](http://hcalts.cern.ch/cgi-bin/ePortage/testSetup.py). Five of these tests are python scripts which will be run on boards that have passed the more basic tests. These five script tests are described below.

## The Acceptance Test Scripts
A list of the acceptance test scripts, displaying the associated [database name](http://hcalts.cern.ch/cgi-bin/ePortage/testSetup.py):

1. `at_ped.py`: "raw ped"
1. `at_reg.py`: "register test"
1. `at_lnk.py`: "link pattern"
1. `at_cid.py`: "cap ID rotation"
1. `at_ici.py`: "Internal Q Inj."
