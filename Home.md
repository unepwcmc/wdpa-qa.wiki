# RAMBO: a Quality Assurance Tool for the World Database on Protected and Conserved Areas
This document is to guide you through the usage of RAMBO, a quality assurance tool developed for the World Database on Protected and Conserved Areas (WDPCA).

RAMBO was created to make the quality assurance of the WDPCA more systematic, efficient, thorough, and less labour-intensive. RAMBO finds the errors and creates an error report in Excel where the nature and number of errors can be explored. Subsequent changes to the WDPCA data need to be made manually.

***

A description of the QA checks can be found on the [next page](https://github.com/unepwcmc/wdpa-qa/wiki/Description-of-QA-Checks).

***

## Installing and using RAMBO in ArcGIS Pro
1. Download the QA tool from this GitHub repository.
1. Unzip the file in a folder of your choosing.
1. Open a project in ArcGIS Pro.
1. On the ribbon, under Insert --> Toolbox --> Add Toolbox.
1. Go to the folder where you unzipped the tool, select the .atbx file (with red icon), and press 'OK'.
1. Open the Catalog pane --> Toolboxes --> The WDPCA QA toolbox should now be visible.
1. Expand the toolbox, so that the embedded scripts (polygons and points) become visible.
1. Double-click the script to run.
1. Specify the input table (feature layer) to be checked, and the output directory.
1. Click Run and click 'View Details' if you wish to see the progress.
1. The Excel output will be present in the previously specified output directory.

***

For further details please refer to https://github.com/Yichuans/wdpa-qa/wiki