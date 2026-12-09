# NELCHINA CARIBOU WINTER HOTSPOT ANALYSIS

<img width="3300" height="2550" alt="HotspotAnalysis_with_StudyArea" src="https://github.com/user-attachments/assets/0edd0599-dcef-405b-8d3a-dcb1607956c9" />

# Overview
This project automates caribou winter concentrations using ArcPy and Getis-Ord Gi* hotspot analysis.

The workflow evaluates relationships among:
  - Winter GPS Observations
  - Wildfire History
  - Spruce-Lichen Habitat Availability

# Portfolio Note
This repository represents one project within a broader GIS and ArcPy portfolio.

Additional projects include:
  - Moose Home Range Analysis
  - Black Bear Habitat Suitability Modeling
  - Black Bear Corridor Connectivity Analysis
  - Blue Whale & Fin Whale Vessel Conflict Assessment
  - Terrain-Based Vineyard Heat & Water Stress Risk Modeling

View the complete portfolio on my GitHub profile: https://github.com/adrie7624 

# Relationship to the StoryMap
This project builds on the winter caribou hotspot analysis presented in the corresponding StoryMap by automating the workflow and expanding upon the original research question through additional exploratory analyses.

Primary ecological question:
Given the spruce-lichen land-cover data (i.e., habitat essential to caribou sustainability during winter), where within suitable habitat is movement most concentrated, and what does this reveal about winter range use?

The automation developed in this repository expands that analysis through programmable workflows and additional exploratory analyses, including:
  - Hotspot comparisons across fire years
  - Burned-acreage thresholds
  - Comparisons between vegetation classes
  - Habitat-patch size thresholds

The primary hotspot analysis remains the core research question, while the automated workflow provides additional tools for investigating potential habitat and disturbance relationships.

# REPOSITORY CONTENTS
 - Hippard_AutomationReport.pdf
    - Complete project report including Abstract, Introduction, Datasets, Methods, Results, Discussion, and Conclusion.
 - Hippard_CaribouAutomation_GitHub_COPY.ipynb
    - ArcPy automation workflow implementing hotspot, fire-history, and vegetation analyses.
 - README.md
    - Repository Overview, Project Description, Workflow Documentation, and Maps of Results.

# METHODS
  - ArcGIS Pro
  - ArcPy
  - Getis-Ord Gi*
  - Spatial Join
  - Fishnet Aggregation
  - User Input
  - Loops and Conditionals for Fire and Vegetation Analysis

# USER INPUTS
  - Hotspot Search Distance
  - Burn Acreage
  - Habitat Patch-Size Threshold

# LOOPS & CONDITIONALS
  - Fire Analysis
      - Iterates through individual fire years
      - Evaluates hotspot overlap with fire perimeters
      - Applies user-defined burned-acreage threshold
      - Reports qualifying fire polygons by year
  - Vegetation Analysis
      - Iterates through vegetation classes
      - Evaluates habitat occurrence within hotspot areas
      - Applies user-defined patch-size threshold
      - Reports qualifying habitat patches by vegetation class

# SPATIAL ANALYSIS RESULTS
  - Hotspot Analysis (Getis-Ord Gi*) Map
    <img width="3300" height="2550" alt="HotspotAnalysis_with_StudyArea" src="https://github.com/user-attachments/assets/7f6102da-a178-46dd-98ae-5228ad31c6b9" />

  - Winter Range Hotspots & Wildfire History Map
    <img width="3300" height="2550" alt="WinterRangeHotspots_and_WildfireHistory" src="https://github.com/user-attachments/assets/fb77e105-cf2f-4eb3-8dae-61684505ec23" />

  - Winter Range Hotspots & Spruce-Lichen Habitat Map
    <img width="3300" height="2550" alt="WinterRangeHotspots_and_SpruceLichenHabitat" src="https://github.com/user-attachments/assets/365af918-07fb-4912-837d-198298065f0f" />

# SKILLS DEMONSTRATED
  - GIS Automation
  - Python Scripting
  - Wildlife Ecology
  - Spatial Statistics
  - Geoprocessing Workflow Development

# Data Sources
GPS Collar Data provided by:

Caribou GPS data Nelchina Herd AK 1999-2002

Joly, K., B. W. Dale, W. B. Collins, and L. G. Adams. 2003. Winter habitat use by female caribou in relation to wildland fire in interior Alaska. Canadian Journal of Zoology 81 (7): 1192-1201. DOI: 10.1139/z03-109.

Historic Fire Perimeters provided by:

Alaska Fire Service. 2024. Alaska Large Fire Database – Historic Fire Perimeters. <https://experience.arcgis.com/experience/55cfb97f8a9b4305bb95b02ac318bddf>. Accessed 9/26/2026.

LANDFIRE EVT: Spruce-Lichen Distribution provided by:

LANDFIRE Program. 2020. Existing Vegetation Type (EVT), Version 1.4.0. <https://landfire.gov/data/FullExtentDownloads>. Accessed 9/26/2026.

MTBS: Fire Pressure & Burn Severity provided by:

MTBS Project. 2024. Monitoring Trends in Burn Severity (Burn Severity Viewer). <https://burnseverity.cr.usgs.gov/viewer/>. Accessed 9/26/2026.

# Author
Adrie Hippard

M.S. Geography & Environmental Sustainability (Geospatial Technologies) 

University of Oklahoma

# NOTES
Input datasets are not included due to size and data-distribution limitations.
