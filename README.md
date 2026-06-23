# GIS-based-Accessibility-Analysis-Public-Transport-Network
Used QGIS and open spatial data to quantify and improve public transport accessibility for a rural county (~100,000 residents) southwest of Munich
Analyzed and proposed improvements to the rural public transport network in Miesbach County, Bavaria, using GIS-based spatial analysis and GTFS data across five dimensions: intermodal connectivity, service frequency, stop accessibility, on-demand services, and operating hours.

Key outtakes:
- Performed isochrone analysis in QGIS to identify coverage gaps — found only 60% of the population within 500m of a transit stop
- Proposed 25+ new bus stops to raise accessibility coverage to 90%
- Identified frequency deficiencies and redesigned schedules, improving 30-minute headway coverage by 18%
- Modeled cost/vehicle-kilometer impact of proposed changes (+3.26% from new stops, +2.17% from new trips)
- Extended on-demand service (HOKI) coverage analysis toward 100% accessibility in Holzkirchen
  
**Tools:** QGIS, GTFS data, spatial accessibility analysis (isochrones)
**Team:** 5-person group project
**My Role:** I led the spatial/GIS component of the analysis: measuring how much of the population actually has convenient access to public transport, and where to add stops to close the gaps.

## What I did
- **Built 500m isochrones** around every public transport stop in Miesbach County using QGIS, combining 2017 census population data with GTFS (General Transit Feed Specification) stop data
- **Quantified accessibility coverage**: found that only 60% of the county's population lives within a convenient walking distance (500m) of a transit stop
- **Mapped accessibility gaps per municipality**, identifying Irschenberg (72% unserved) and Tegernsee (55.8% unserved) as the most underserved areas
- **Proposed 25+ new stop locations** across 16 municipalities, matched to existing bus lines, to raise coverage toward a 90% target
- **Ran a separate 200m isochrone analysis** for the HOKI on-demand shuttle service in Holzkirchen, measuring coverage at 89% and identifying 4 additional stop locations to close remaining gaps toward 100% coverage
- **Produced all spatial visualizations** in the final report: population/stop distribution maps, underserved-population charts, and on-demand service coverage maps
  
## Team
Corinna Kinkela, Kiran Chataut, Muhammad Hassan Nasir, Pavithra Srinivas, Viraj Patel
Supervised by César Núñez and Prof. Dr.-Ing. Antonios Tsakarestos, TUM Chair of Transportation Systems Engineering / Chair of Traffic Engineering and Control
