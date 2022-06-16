(very early draft, first proposed as an OpenDRR administrative task during [Sprint 59](https://github.com/OpenDRR/opendrr/wiki/Sprint-59#opendrr-administrative) on May 30, 2022)

## Overview

1. Our Research Scientists and Earthquake Scenarios Analysts (e.g. [Tiegan E. Hobbs](http://tieganhobbs.com/) and [Jeremy Rimando](https://www.jeremyrimando.com/)) create new scenarios (by creating [earthquake-scenarios](https://github.com/OpenDRR/earthquake-scenarios)/[initializations](https://github.com/OpenDRR/earthquake-scenarios/tree/master/initializations)/*.ini files?), then run [scripts/run_OQStandard.sh](https://github.com/OpenDRR/earthquake-scenarios/blob/master/scripts/run_OQStandard.sh) which calls OpenQuake v3.11 and other post-processing Python scripts (consequences?  weighted average?) to complete calculations resulting in HDF5 DataStores (in oqdata) and CSV files (which are eventually uploaded (`git push`) to the [earthquake-scenarios/FINISHED](https://github.com/OpenDRR/earthquake-scenarios/tree/master/FINISHED) directory.

## References

* [A Mini Manual for Running OpenQuake Canada](https://github.com/OpenDRR/earthquake-scenarios/blob/master/DraftOF_RunningOQCanada.pdf <https://github.com/OpenDRR/earthquake-scenarios/blob/master/DraftOF_RunningOQCanada.pdf>