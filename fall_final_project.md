## Wildfire Impacts to Mule Deer Migration in California

This project sought to answer the question: Did the Dixie Fire impact Mule Deer migration in northern California?

The Dixie Fire occurred in northern California in 2021. The Dixie Fire started in Butte County, California and spread to four other counties: Plumas, Shasta, Lassen, and Tehama (Figure 1). Active for 104 days (13 Jul - 25 Oct 2021), it was the longest burning California wildfire in recent history. The Dixie Fire burned 963,309 acres, destroyed 1311 structures, and caused one fatality. [1] The fire was started when a tree fell into active power lines. [2] The Dixie Fire is listed by California Department of Forestry and Fire Protection (CALFIRE) as the second largest and the sixteenth most destructive fire in California recorded fire history. [3] The Dixie Fire was also the first fire with suppression costs greater than $500 million ($637 million). [4] 

Figure 1. Dixie Fire boundary across five California counties

There are a number of factors that contributed to the severity of the Dixie Fire. The Dixie Fire occurred during the hottest recorded summer to date in 2021. The two years leading up to the fire were characterized by below average precipitation (<50%) and an early spring snowmelt, conditions which are recognized as contributory to rapid fire spread and extreme fire behavior. The Dixie Fire was categorized as a “plume-driven Mega fire.” [4] A plume-dominated wildland fire is defined as a “wildland fire whose activity id determined by the convection column” and the convection column is defined as “The rising column of gases, smoke, fly ash, particulates, and other debris produced by a fire. The column has a strong vertical component indicating that buoyant forces override the ambient surface wind.” [5] A plume-driven fire effectively creates its own weather and that weather can create situations where the plume can sustain existing burning areas and also extend the fire well beyond current boundaries by lofting embers away from the source fire. [6, 7]

The Dixie Fire is one of several recent "Mega fires" that have been characteristic of wildfire seasons in recent years. Per the Western Fire Chiefs Association, the earliest known wildfire in California history was in 1889. This fire burned around 300,000 acres and held the distinction of being the largest acreage burned in state history until 2018. [8] Since 2018, California wildfires have increased in frequency, size, and severity. With these increases, the impact to California wildlife has also grown. 

Deer are found throughout the state of California and as a result Mule deer are considered a “useful” study species for effects of wildfire due to their abundance and distribution across many forest ecosystems. [9] They are often highlighted as a representative species for identifying habitat and wildlife impacts and management considerations. Mule deer (_Odocoileus hemionus_) are the primary species of deer observed in California. There are several subspecies of mule deer and specifically two subspecies of mule deer found in northern California, _Odocoileus hemionus columbianus_ or Columbian black-tailed deer and _Odocoileus hemionus hemionus_ called Rocky Mountain mule deer or sometimes just mule deer. The footprint of the Dixie Fire overlaps with the same counties that encompass the habitat of the East Tehama deer herd (ETDH). (Figure 2) The ETDH is primarily comprised of the black-tailed deer subspecies and also California's largest migratory population of deer. 

Figure 2. Overlap of the East Tehama deer herd ranges with the boundary of the Dixie Fire (2021)

The ETDH is one of several migratory herds in California. Their winter range is in eastern Tehama and north-central Butte counties. They reside there from October to April. Their summer range is in eastern Tehama, western Plumas, northeastern Butte, northwestern Lassen, and southeastern Shasta counties. They are in residence in the summer range from May to September. Migration studies have shown fall migrations to span from late August to early November with stopovers falling mostly in September and the average migration period, including stopover time, taking 30 days. From the same study, spring migrations spanned from mid-March to late May with stopovers falling mostly in April and the average migration period taking 21 days. ETDH deer are noted to migrate longer distances than many other herds in California. The referenced study data saw migration distances averaging 69 km with specific routes ranging from 38 to 101 km. [10] 

A number of studies have been conducted to examine the impact of wildfires on deer in California. The data remains limited, because such studies cannot be planned for and have occurred largely when studies have been established in or near a region that experienced a wildfire and researchers were able to pivot or expand their data collection to capture fire-related data. Deer have been generally observed to vacate burned sites in favor of unburned sites in the period immediately after a fire. The timeline of return of deer to a burned site depends on the regeneration of vegetation but may also be impacted by the suitability of the burned habitat to facilitate predator avoidance. Forage quantity for mule deer has been observed to decrease in the first year after a fire and increase in subsequent years, sometimes with higher quantities in the first several years before returning to pre-fire quantities. [9] Some work has suggested that mule deer are considered resilient to wildfire and may benefit from vegetation changes driven by wildfires, depending on the fire size and severity. It has also been shown that while the deer flee a fire area for adjacent territory during the event, the change in presence density to the adjacent areas does not persist in subsequent years, which may indicate a return to the fire area or the selection of a different area to inhabit. [11] Studies examining mule deer migratory behavior have revealed that mule deer generally migrate along “traditional routes” and return to the same seasonal ranges on either end of those migrations. [12] Furthermore, while many migratory large herbivores have demonstrated plasticity to their migratory status and migratory routes, mule deer have been observed not to have the same degree of flexibility and have demonstrated strong adherence to their migration routes from year to year. [13] This makes mule deer potentially more susceptible to the impacts of wildfires and other human activity within their migratory ranges. 

Data collected to explore the impact of the Dixie Fire on mule deer in northern California consisted of:
* geographic boundary for the Dixie Fire,
* geographic boundaries for the California counties encompassing the fire and the adjacent counties,
* mule deer observations from the Global Biodiversity Information Facility (GBIF), and
* Normalized Difference Vegetation Index (NDVI) data

The geographic boundary for the Dixie Fire was downloaded from the CAL FIRE / CA REST API for historical fires [14]. There were multiple fire events that downloaded with the fire name of "Dixie" so the data was further filtered to only retain the dataset tagged with the year 2021. Geographic boundaries for California counties were downloaded from Open Street Map by specifying county names. The counties selected included the five counties that were impacted by the Dixie Fire (Butte, Lassen, Plumas, Shasta, and Tehama) as well as the next county adjacent to each of those counties, including Washoe County, Nevada, which is the county adjacent to Lassen County, CA to the east. Three different geometry sets were configured to support the analysis. The first was just the fire boundary. The second was all of the selected counties. The third set subtracted the fire boundary from the selected counties and made the area within the fire boundary its own geometry and adjusted the geometries of the impacted counties to only the non-fire areas. (Figure 3)

Figure 3. Selected counties impacted by the Dixie Fire and the adjacent counties

Mule deer observations were downloaded from GBIF for the species _Odocoileus hemionus_ in the United States from 2019 to 2025. Mule deer observations were then filtered by assigning the geographic data from the selected California counties and the wildfire boundary. Observations were calculated for months (with year specified) and geographic regions. The data was normalized by date and region. The normalized occurrence data was then plotted by month and region (counties plus fire area) visualize the distribution and periodicity of mule deer presence within the regions (Figure 4). 

Figure 4. Mule Deer normalized occurrence totals by geographic region and month 

Figure 5 shows the normalized occurrences for the fire boundary only. This plot shows that mule deer would only be expected to be present within the fire boundary between the months of April and August, which aligns with mule deer summer range of May through September. The plot also shows no reported observances of mule deer within the fire boundary during the months of the Dixie Fire (July through October). This is not unexpected though it is not possible to ascertain if the zero values are due to the evacuation of animals due to the fire or due to the fact that observers would not have been allowed within the fire boundary to attempt to collect observation data. Regardless of the cause, the data from the years around the fire year show that the observations for those months are not consistent with established patterns of observations. 

Figure 5. Mule deer normalized occurrence totals for the Dixie Fire boundary 

NDVI data was downloaded using the geometries discussed above to facilitate examination of NDVI values within and outside of the fire boundary. The data selected also covered the period of 2019 to 2025 to align with the animal observation data. 



#### References
1. California Department of Forestry and Fire Protection. (n.d.). Dixie Fire. Retrieved 11 2026, from California Department of Forestry and Fire Protection: https://www.fire.ca.gov/incidents/2021/7/13/dixie-fire
2. California Public Utilities Commission. (2023). Incident Number W20210713-01. Incident Investigation Report, Wildfire Safety and Enforcement Division, Safety and Enforcement Division. Retrieved 11 22, 2026, from https://www.cpuc.ca.gov/-/media/cpuc-website/divisions/safety-and-enforcement-division/investigations-wildfires/dixie-fire-investigation-report.pdf
3. California Department of Forestry and Fire Protection. (2026, 11 23). Statistics. Retrieved 11 2026, from California Department of Forestry and Fire Protection: https://www.fire.ca.gov/our-impact/statistics
4. Taylor, A. H., Harris, L. B., & Skinner, C. N. (2022). Severity patterns of the 2021 Dixie Fire exemplify the need to increase low-severity fire treatments in California's forests. Environmental Research Letters, 17. doi:10.1088/1748-9326/ac7735
5. National Wildfire Coordinating Group. (2026, 10 14). NWGC Glossary of Wildland Fire, PMS 205. Retrieved from National Wildfire Coordinating Group: https://www.nwcg.gov/publications/pms205/nwcg-glossary-of-wildland-fire-pms-205
6. Lareau, N. (2025). Plume Dynamics Drive Extreme Long-Range Spotting During California's Dixie Fire. Journal of Geophysical Research: Atmospheres, 130(9). doi:https://doi.org/10.1029/2024JD043167
7. Wageningen University and Research Centre. (2026, 10 11). Measuring wildfire plumes to predict extreme fire behavior. Retrieved from PreventionWeb: https://www.preventionweb.net/news/measuring-wildfire-plumes-predict-extreme-fire-behaviour
8. Western Fire Chiefs Association. (2025, 1 22). History of California Wildfires. Retrieved from Western Fire Chiefs Association: https://wfca.com/wildfire-articles/history-of-california-wildfires/
9. White, C. Q., Bush, J. P., & Sacks, B. N. (2023). Deer dietary responses to wildfire: Optimal foraging, individual specialization, or opportunism? Molecular Ecology. doi:10.1111/mec.17185
10. Hill, S. C., & Figura, P. J. (2020). Migration and Seasonal Ranges of the Eastern Tehama deer herd in Northern California. California Fish and Wildlife, 106(2), 170-185.
11. Brazeal, J. L., Sollmann, R., & Sacks, B. N. (2021). Noninvasive genetic surveys before and after a megafire detect displacement of migratory mule deer. bioRxiv. doi:10.1101/2021.05.21.445205
12. Lendrum, P. E., Anderson Jr., C. R., Monteith, K. L., Jenks, J. A., & Bowyer, R. T. (2013). Migrating Mule Deer: Effects of Anthropogenically Altered Landscapes. PLoS ONE, 8(5). doi:10.1371/journal.pone.0064548
13. Sawyer, H., Merkle, J. A., Middleton, A. D., Dwinnell, S. P., & Monteith, K. L. (2019). Migratory plasticity is not ubiquitious among large herbivores. Journal of Animal Ecology, 88(3), 450-460. doi:10.1111/1365-2656.12926
14. California Department of Forestry and Fire Protection. (2025, 5). Historical Wildland Fire Perimeters: California Fire Perimeters (all). Retrieved from California State Geoportal: https://gis.data.ca.gov/datasets/CALFIRE-Forestry::california-fire-perimeters-all/about












Tutella, F. (2022, June 27). California's Dixie Fire shows impact of legacy effects, prescribed burns. Retrieved from Penn State Earth and Mineral Sciences: https://www.psu.edu/news/earth-and-mineral-sciences/story/californias-dixie-fire-shows-impact-legacy-effects-prescribed



