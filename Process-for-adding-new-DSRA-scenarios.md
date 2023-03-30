# Process for Adding New DSRA Scenarios

Status: Work-in-progress early draft, last updated on 30 Mar 2023

Please click on ▶/▲ to expand/collapse each section.

<details>
<summary><h2>1. Design a new DSRA scenario and run OpenQuake</h2></summary>

This is usually done by our Seismic Risk Research Scientist [Tiegan E. Hobbs](http://tieganhobbs.com/) and helpers (e.g. Earthquake Scenarios Analyst [Jeremy Rimando](https://www.jeremyrimando.com/)).

1. Design new <abbr title="Deterministic Seismic Hazard Assessment">DSRA</abbr> scenarios.

2. Run OpenQuake (and related scripts) to generate scenario Hazard, Damage, Consequence, and Risk outputs using the Canadian datasets and functions produced by NRCan and partners.

   This is done by running [scripts/run_OQStandard.sh](https://github.com/OpenDRR/earthquake-scenarios/blob/master/scripts/run_OQStandard.sh) which calls OpenQuake (currently v3.11) and other post-processing Python scripts (consequences?  weighted average?) to complete calculations resulting in HDF5 DataStores (in oqdata) and CSV files.

   This can be run on any compatible machine, whether your local computer (e.g. personal MacBook, physical Linux installation, Linux in WSL2, Linux in VirtualBox, etc.) or in an AWS EC2 instance.

3. Upload (`git push`) the results to the [FINISHED](https://github.com/OpenDRR/earthquake-scenarios/tree/master/FINISHED) directory in the OpenDRR/earthquake-scenarios repository.

Please refer to [DraftOF_RunningOQCanada.pdf](https://github.com/OpenDRR/earthquake-scenarios/blob/master/DraftOF_RunningOQCanada.pdf) (Hobbs, T.E., Journeay, J.M., Rotheram, D., 2022?. A Mini Manual for Running OpenQuake Canada, Draft Open File) for more information.  The following table is extracted from page 5 of that manual, with minor modifications.

### Table 1: An example set of the files used to run OpenQuake.

| Repository| [OpenDRR/earthquake-scenarios](https://github.com/OpenDRR/earthquake-scenarios) _(public)_ |
| --- | --- |
| Run Script | [scripts/run_OQStandard.sh](https://github.com/OpenDRR/earthquake-scenarios/blob/master/scripts/run_OQStandard.sh) |
| Hazard Initialization | [initializations/s_Hazard_SIM9p0_CascadiaInterfaceBestFault.ini](https://github.com/OpenDRR/earthquake-scenarios/blob/master/initializations/s_Hazard_SIM9p0_CascadiaInterfaceBestFault.ini) |
| Damage Initialization | [initializations/s_Damage_SIM9p0_CascadiaInterfaceBestFault_b0_b.ini](https://github.com/OpenDRR/earthquake-scenarios/blob/master/initializations/s_Damage_SIM9p0_CascadiaInterfaceBestFault_b0_b.ini)<br>[initializations/s_Damage_SIM9p0_CascadiaInterfaceBestFault_r1_b.ini](https://github.com/OpenDRR/earthquake-scenarios/blob/master/initializations/s_Damage_SIM9p0_CascadiaInterfaceBestFault_r1_b.ini)
| Risk Initialization | [initializations/s_Risk_SIM9p0_CascadiaInterfaceBestFault_b0_b.ini](https://github.com/OpenDRR/earthquake-scenarios/blob/master/initializations/s_Risk_SIM9p0_CascadiaInterfaceBestFault_b0_b.ini)<br>[initializations/s_Risk_SIM9p0_CascadiaInterfaceBestFault_r1_b.ini](https://github.com/OpenDRR/earthquake-scenarios/blob/master/initializations/s_Risk_SIM9p0_CascadiaInterfaceBestFault_r1_b.ini) |
| Rupture | [ruptures/rupture_SIM9p0_CascadiaInterfaceBestFault.xml](https://github.com/OpenDRR/earthquake-scenarios/blob/master/ruptures/rupture_SIM9p0_CascadiaInterfaceBestFault.xml) |
| Consequence | [scripts/consequences-v3.10.0.py](https://github.com/OpenDRR/earthquake-scenarios/blob/master/scripts/consequences-v3.10.0.py)<br>[scripts/Hazus_Consequence_Parameters.xlsx](https://github.com/OpenDRR/earthquake-scenarios/blob/master/scripts/Hazus_Consequence_Parameters.xlsx) |

| Repository | [OpenDRR/openquake-inputs](https://github.com/OpenDRR/openquake-inputs) _(public)_ |
| --- | --- |
| Sites | [earthquake/sites/regions/site-vgrid_BC.csv](https://github.com/OpenDRR/openquake-inputs/blob/main/earthquake/sites/regions/site-vgrid_BC.csv) |
| Fragility | [earthquake/vulnerability/structural_fragility_CAN.xml](https://github.com/OpenDRR/openquake-inputs/blob/main/earthquake/vulnerability/structural_fragility_CAN.xml) |
| Vulnerability | [earthquake/vulnerability/vulnerability_contents_CAN.xml](https://github.com/OpenDRR/openquake-inputs/blob/main/earthquake/vulnerability/vulnerability_contents_CAN.xml)<br>[earthquake/vulnerability/vulnerability_nonstructural_CAN.xml](https://github.com/OpenDRR/openquake-inputs/blob/main/earthquake/vulnerability/vulnerability_nonstructural_CAN.xml)<br>[earthquake/vulnerability/vulnerability_occupants_CAN.xml](https://github.com/OpenDRR/openquake-inputs/blob/main/earthquake/vulnerability/vulnerability_occupants_CAN.xml)<br>[earthquake/vulnerability/vulnerability_structural_CAN.xml](https://github.com/OpenDRR/openquake-inputs/blob/main/earthquake/vulnerability/vulnerability_structural_CAN.xml) |
| Mapping | [earthquake/vulnerability/CanSRM1_TaxMap_b0.csv](earthquake/vulnerability/CanSRM1_TaxMap_b0.csv)<br>[earthquake/vulnerability/CanSRM1_TaxMap_r1.csv](earthquake/vulnerability/CanSRM1_TaxMap_b0.csv) |
| Exposure | [exposure/general-building-stock/oqBldgExp_BC.xml](https://github.com/OpenDRR/openquake-inputs/blob/main/exposure/general-building-stock/oqBldgExp_BC.xml)<br>[exposure/general-building-stock/oqBldgExp_BC.csv](https://github.com/OpenDRR/openquake-inputs/blob/main/exposure/general-building-stock/oqBldgExp_BC.csv) |

| Repository | [OpenDRR/CanadaSHM6](https://github.com/OpenDRR/CanadaSHM6) _(currently in private trial)_ |
| --- | --- |
| GPME | OpenQuake_model_files/gmms/LogicTree/OQ_classes_NGASa0p3weights_interface.xml |
</details>

<details open>
<summary><h2>2. Fix-up and create PR for new DSRA scenarios (e.g. by Jeremy)</h2></summary>

### Background

- Anthony simply duplicated Jeremy Rimando Google Drive structure and made no attempt to make it fit OpenDRR/earthquake-scenarios
- Damon created OpenDRR/DSRA-processing to automate the fix-up and addition of these scenarios to OpenDRR/earthquake-scenarios
- Tiegan checked the validity of each scenarios, and determined that 17 of the scenarios are good for publishing right now.
- 4 of the scenarios were added in October (?) 2022; 3 of which are subsequently renamed (awaiting PR review in late March 2023):
  1. ~~ACM7p4_BurwashLanding~~ ACM7p4_DenaliFault (No. 3)
  2. ~~ACM4p9_Capilano5~~ ACM4p9_GeorgiaStraitFault (No. 4)
  3. SCM5p0_Montreal (No. 7)
  4. ~~SCM5p5_Ottawa~~ SCM5p5_ConstanceBay (No. 9)
- 13 are being added (March – April 2023), see https://github.com/OpenDRR/earthquake-scenarios/issues/74#issuecomment-1410705741


* https://github.com/OpenDRR/DSRA-processing/blob/main/README.md

> # DSRA-processing
> For processing of new scenarios before moving them to earthquake-scenarios repo
>
> Steps:
>
> 1. Create new branch - use format "scenarios-Y.M.D.Time", ex. scenarios-2022.09.13.1126
>
> 2. Add scenario files to their respective directories:
>     - 7 files (.csv or .xz) per scenario to /FINISHED: s_consequnces b0 and r1, s_dmgbyasset b0 and r1, s_lossesbyasset b0 and r1, and s_shakemap
>     - 5 files (.ini) per scenario to /initializations: s_Damage b0 and r1, s_Hazard, s_Risk b0 and r1
>     - One rupture_ .xml file per scenario to /ruptures
>
> 3. Delete the README.md files in those three directories.
>
> 4. Push new branch, github action will process the files, and open PR to merge new scenarios in earthquake-scenarios repo.
>
> 5. Branch can then be used for stack build to generate data for added scenarios.

### What Anthony learned from Damon’s observations and insights:

- "One rupture_ .xml file per scenario to /ruptures, so that's why Tiegan uses the rupture file name (and not the initialization files) to refer to certain events!

### Brainstorming: How Anthony deviates from Damon’s procedure (or to elaborate on the procedure)

- Instead of scenarios-Y.M.D.Time, I tend to use what I call the "codename" of the event.
- Try to create a branch for each scenario (like Damon does), but will see if I can "stack" (rebase) them on top of one another to create one big PR
- If there are any large files, may need to commit them over several commits... (maybe not needed here because we are using Git LFS?) to be confirmed
- TODO

</details>

<details open>
<summary><h2>3. Generate outputs and summaries for GitHub Pages?</h2></summary>

### Goals

Generate the necessary summary, map preview, etc. for:

1. Data and Download (?) page for earthquake-scenarios, see <https://opendrr.github.io/earthquake-scenarios/en/index.html>
2. For data needed by stack build (TODO: which files exactly?)
3. For RiskProfiler at <https://www.riskprofiler.ca>, e.g. FINISHED/scenarios.csv (TODO: check to see how HabitatSeven is using that file, and whether there are other files.)

### Steps

1. Run ../scripts/TakeSnapshot.py for each new scenario, using values from the .csv filenames

   This is to generate the map preview image (.png) and summary file (.md).
   See [commit e79aed6](https://github.com/OpenDRR/earthquake-scenarios/pull/77/commits/e79aed677ede45301b804c589c471dafc5b4079b) for an example.

   1. cd into FINISHED directory

   2. run `python3 ../scripts/TakeSnapshot.py {scenario name} {EXPO} {HAZ} {DMGb0} {DMGr1} {LOSSb0} {LOSSr1}` where:
      * EXPO (b or s) from last letter of scenario .csv file names
      * HAZ from s_shakemap .csv filename
      * DMGb0 from s_dmgbyasset .csv filename following b0_
      * DMGr1 from s_lossesbyasset .csv filename following r1_
      * LOSSb0 from s_lossesbyasset .csv filename following b0_
      * LOSSr1 from s_lossesbyasset .csv filename following r1_

      For example:
      ```
      ../scripts/TakeSnapshot.py ACM4p9_GeorgiaStraitFault b 1 2 3 4 5
      ../scripts/TakeSnapshot.py ACM7p4_DenaliFault b 181 182 183 184 185
      ../scripts/TakeSnapshot.py SCM5p5_ConstanceBay b 118 119 120 121 122
      ```

2. Run ../scripts/FinishedMap.sh from FINISHED directory

   which updates FinishedScenarios{,Fr}.geojson, FinishedScenarios.md and scenarios.csv files.

3. Add French translations for added scenarios

   The descriptions are currently translated using DeepL Translator (deepl.com) with the following adjustments:

   - Quotation marks are replaced with guillemets « »
   - U+202F ` ` NARROW NO-BREAK SPACE (NNBSP) (espace fine insécable) are used before %, », and after «.
   - Typewriter apostrophes (') are replaced with typographic apostrophes (’)

4. Edit docs/_pages/{en,fr}/dsra_scenario_map.md to fix map extents

5. Commit GeoPackage files in FINISHED/geopackages/ directory.

   (TODO: Explain why; is it for Downloads on GitHub Pages?  Are the files made available via release assets?  Which GitHub Actions workflow?)

6. Run Jekyll locally to preview the GitHub Pages

   Anthony’s port 4000 is taken up by NoMachine, so he runs the following instead:
   ```
   bundle exec jekyll serve --trace --baseurl '' --port 4001
   ```

7. Upload/push the resulting changes to GitHub.  You can push to your own fork (e.g. https://anthonyfok.github.io/earthquake-scenarios/)

8. Create a pull request

9. After the pull request has been reviewed and merged, create/tag a new release.  This will trigger the upload of release assets which are referenced by the final GitHub Pages

10. Check <https://opendrr.github.io/earthquake-scenarios/> to make sure everything is OK.

    - Check if the GeoPackage files are downloadable (make sure the release version, say, v1.4.4, is in the URL)
    - Click on each map and check if it is showing the correct location (map extent) with correct shakemap data (vector tiles)
    - TODO: more checks?
</details>

<details>
<summary><h2>4. Update scripts in OpenDRR/model-factory</h2></summary>

Create/modify SQL and Python scripts in the OpenDRR/model-factory repository where necessary for the new DSRA scenarios.
</details>

<details>
<summary><h2>5. Update pygeoapi config file</h2></summary>
</details>

<details>
<summary><h2>6. Do the “Stack build” at OpenDRR/opendrr-api</h2></summary>

TODO

1. python/build_exposure_ancillary.sh
2. python/add_data.sh
</details>

<details>
<summary><h2>7. Import to Elasticsearch</h2></summary>

TODO

This is part of the “stack build”
</details>

<details>
<summary><h2>8. Export Elasticsearch indices using Elasticdump</h2></summary>

TODO
</details>

<details>
<summary><h2>9. Generate GeoPackage files (?)</h2></summary>

TODO (Is this the right place?)
</details>

<details>
<summary><h2>10. Generate vector tiles</h2></summary>

TODO

Using GeoServer (or Tippecanoe, ogr2ogr, etc.)
</details>

<details>
<summary><h2>11. Add the new DSRA scenarios to WordPress (by HabitatSeven initially)</h2></summary>

TODO
</details>

<details>
<summary><h2>12. Deploy to AWS for RiskProfiler, Kibana dashboard, etc. (Arash)</h2></summary>

TODO

See "Riskprofiler Deployment Process - v2.docx" by Arash Malekzadeh (GCDocs)
</details>

----

## Questions/TODO

1. What are all the different types of GeoPackage files, where are they, and what are they for?
   - OpenDRR/boundaries: \*.7z, hexgrid_3857/\*.7z, hexgrid_4326/\*.7z
   - OpenDRR/national-human-settlement: physical-exposure/data/\*.zip, social-fabric/data/\*.zip
   - OpenDRR/seismic-risk-model: data/national/psra\_\*.zip, data/province/??/psra\_\*.zip
   - OpenDRR/earthquake-scenarios: FINISHED/geopackages/\*.zip

   In Will’s “indicators” backup:
   - 1.\_national_human_settlement_layers
   - 2.\_seismic_risk
   - 3.\_earthquake_scenario_risk

2. Measure how much RAM is needed by 7-Zip to decompress some of the larger *.7z files.  (Anthony’s computer started swapping heavily when trying to test)

3. List actual commits as examples.

## Why this document

This idea was first proposed as an OpenDRR administrative task during [Sprint 59](https://github.com/OpenDRR/opendrr/wiki/Sprint-59#opendrr-administrative) on May 30, 2022, especially as we prepare for an anticipated tenfold increase in the DSRA scenarios in the future.

## References

* [A Mini Manual for Running OpenQuake Canada](https://github.com/OpenDRR/earthquake-scenarios/blob/master/DraftOF_RunningOQCanada.pdf) <https://github.com/OpenDRR/earthquake-scenarios/blob/master/DraftOF_RunningOQCanada.pdf> by Tiegan Hobbs et al.
* (OpenDRR overview, diagrams)
* https://github.com/OpenDRR/opendrr/blob/master/documentation/GitHub-Pages/Informational%20Architecture-Draft-v1.1.pdf
