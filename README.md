# Urban Heat around LA28 Facilities
## Determining which LA28 facilities have cooler or warmer temperatures than Los Angeles urban heat average

![[elev8la](https://elev8.la/blog/how-many-people-will-attend-la-2028-olympics)](https://ik.imagekit.io/elpqquvzd/content/v1/65d3c0aefe9b024b40b6fa20/7b90de7e-4322-4459-bf6c-03964085b7ec/visionary-ai-1772300141368.webp?format=750w&tr=q-80,f-auto,sqspcdn.com-true)


# Purpose

In the summer of 2028, Los Angeles will host the 2028 Summer Olympic and Paralympic games (LA28). They will take place in July and August when Los Angeles experience its peak summer heat. Many of the events will occur in the some fo the many existing  well-known stadiums, areans, and parks. Seeing as the Olympics is the world's leading international multi-sport competition where the boundaries of human potential are tested, concerns of heat come forth for althletes, workers, and spectators. This analysis looks at 19 confirmed facilities and finds how many degrees above or below the urban average each facility is to determine priority locations for heat mitigation. 


# Repository structure

```
urban-heat-la28-facilities
│   README.md
|   urban-heat-la28.ipynb
|   .gitignore
|    └── data  
         └── tl_2026_us_uac20
         └──  la28-facilities.csv   
```
Data was placed in `.gitignore` due to file size. 

### Data

This analysis rests upon three datasets:

For surface temperature, we access the **Landsat Collection 2 Level-2 surface temeprature** using the MPC catalog. Landsat surface temperature measures the Earth's surface temperature in Kelvin. They are generated from Landsat Collection 2 Level-1 thermal infrared bands, Top of Atmosphere (TOA) reflectance, and many more (check out [this resource](https://www.usgs.gov/landsat-missions/landsat-collection-2-surface-temperature) for more information). The pixels have a resolution of 30 m , which were resampled from the thermal sensor's 100 m resolution. 

For determining urban areas, we use the **Los Angeles urban area** polygons from the Census Bureau's 2026 TIGER/Line shapefiles. The polygons have areas that are determined to be densely developed territory. This remove mountians, deserts, and ocean from the analysis. 

For information on the **LA28** facilities, we use a CSV files with the 19 permanent, on-land facilities in the Los Angeles area. The list comes from the [official LA28 venue list](https://la28.org/en/games-plan/venues.html) and it includes well-known facilities such as the Dodger Stadium, Crypto,com Arena, the Rose Bowl, and others. This file aslp contains the approximate coodinates. The file does not included temporary venues, water venues, nor other venues outside of the Los Angeles area. 


### References

Bureau, US Census. “TIGER/Line Shapefiles.” 14 Oct. 2026, https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html. [Accessed: Dec. 2, 2026]

Galaz-García, Carmen. “LA 28 Facilities.” https://drive.google.com/drive/folders/1USqhiMLyN8GE05B8WJmHabviJGnmAsLP. [Accessed: Dec. 2, 2026]

“How Many People Will Actually Attend the LA 2028 Olympics.” Eleven8 Event Staff, 15 Mar. 2026, https://elev8.la/blog/how-many-people-will-attend-la-2028-olympics.


LA28, “Venues,” LA28. 2026. Available: https://la28.org/en/games-plan/venues.html. [Accessed: Dec 5, 2026]

Landsat Missions. Landsat Collection 2 Surface Temperature. 14 Apr. 2025, https://www.usgs.gov/landsat-missions/landsat-collection-2-surface-temperature.


U.S. Geological Survey, “Landsat Collection 2 Level-2,” Microsoft Planetary Computer. 2026. doi: 10.5066/P9OGBGM6. Available: https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2. [Accessed: Dec. 2, 2026]