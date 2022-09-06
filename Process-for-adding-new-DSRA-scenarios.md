Note: Very early draft.  This idea was first proposed as an OpenDRR administrative task during [Sprint 59](https://github.com/OpenDRR/opendrr/wiki/Sprint-59#opendrr-administrative) on May 30, 2022, especially as we anticipate the DSRA catalogue to grow from 5 scenarios to 45 scenarios in the very near future.

## Overview

1. Design a new <abbr title="Deterministic Seismic Hazard Assessment">DSRA</abbr> scenario

2. a) Generate scenario Hazard, Damage, Consequence, and Risk outputs, and upload the resulting CSV and log files to the FINISHED/ directory in the OpenDRR/earthquake-scenarios repo

   b) Run TakeSnapshot.py for each new scenario, using values from the .csv filenames

   c) Run FinishedMap.sh

3. Create/modify the necessary PostGIS SQL and Python scripts (in the OpenDRR/model-factory repo) to process 

4. Update pygeoapi config file

5. "Stack build" at OpenDRR/opendrr-api which uses the aforementioned SQL and Python scripts etc. to process DSRA scenarios (and prerequisite data) to populate a PostGIS database

6. Import to Elasticsearch

7. Elasticdump

8. Generate geopackages

9. Vector tiles generation using GeoServer (or Tippecanoe, ogr2ogr, etc.)

10. Add the new DSRA scenarios to WordPress (by HabitatSeven initially)

11. Deploy to AWS for RiskProfiler, Kibana dashboard, etc. (Arash)

## Detailed Process

### 1. Design a new DSRA scenario

1. Our Research Scientists and Earthquake Scenarios Analysts (e.g. [Tiegan E. Hobbs](http://tieganhobbs.com/) and [Jeremy Rimando](https://www.jeremyrimando.com/)) design new scenarios (by creating [earthquake-scenarios](https://github.com/OpenDRR/earthquake-scenarios)/[initializations](https://github.com/OpenDRR/earthquake-scenarios/tree/master/initializations)/*.ini files

(usually by our Research Scientists and Earthquake Scenarios Analysts)

### 2. Generate outputs and summaries

a) Generate scenario Hazard, Damage, Consequence, and Risk outputs

Generate scenario Hazard, Damage, Consequence, and Risk outputs using the Canadian datasets and functions produced by NRCan and partners.

This is done by running [scripts/run_OQStandard.sh](https://github.com/OpenDRR/earthquake-scenarios/blob/master/scripts/run_OQStandard.sh) which calls OpenQuake v3.11 and other post-processing Python scripts (consequences?  weighted average?) to complete calculations resulting in HDF5 DataStores (in oqdata) and CSV files (which are eventually uploaded (`git push`) to the [earthquake-scenarios/FINISHED](https://github.com/OpenDRR/earthquake-scenarios/tree/master/FINISHED) directory.

(usually by our Research Scientists and Earthquake Scenarios Analysts)

   b) Run TakeSnapshot.py for each new scenario, using values from the .csv filenames

cd into FINISHED directory

run python3 ../scripts/TakeSnapshot.py {scenario name} {EXPO} {HAZ} {DMGb0} {DMGr1} {LOSSb0} {LOSSr1}
* EXPO (b or s) from last letter of scenario .csv file names
* HAZ from s_shakemap .csv filename
* DMGb0 from s_dmgbyasset .csv filename following b0_
* DMGr1 from s_lossesbyasset .csv filename following r1_
* LOSSb0 from s_lossesbyasset .csv filename following b0_
* LOSSr1 from s_lossesbyasset .csv filename following r1_

c) Run FinishedMap.sh from FINISHED directory

### 3. TODO

## References

* [A Mini Manual for Running OpenQuake Canada](https://github.com/OpenDRR/earthquake-scenarios/blob/master/DraftOF_RunningOQCanada.pdf) <https://github.com/OpenDRR/earthquake-scenarios/blob/master/DraftOF_RunningOQCanada.pdf> by Tiegan Hobbs et al.

* (OpenDRR overview, diagrams)
* https://github.com/OpenDRR/opendrr/blob/master/documentation/GitHub-Pages/Informational%20Architecture-Draft-v1.1.pdf
* more...

* "Riskprofiler Deployment Process - v2.docx" by Arash Malekzadeh
