+++
title = "Leveraging Mobility Data to Understand Movement Patterns After Disasters"
authors = ["Giuliano Cornacchia", "Maria Sol Tadeo"]
categories = ["Case Study"]
partner = ["Veraset"]
dev_partner = ["World Bank"]
tags = ["Disaster Risk Management", "Urban Development"]
links = ["https://worldbank.github.io/eca-resilience/notebooks/Earthquake_report.html"]
date = 2026-12-07T00:00:00Z
+++

After a major earthquake, understanding where people are moving and gathering can help emergency teams assess needs and plan their response. However, damage to infrastructure and disruptions to communications can make these patterns difficult to observe, especially across a large affected area.

On February 6, 2023, two powerful earthquakes struck southeastern Türkiye and northwestern Syria, claiming more than 50,000 lives in Türkiye alone and displacing millions of people.

A World Bank Group analysis used aggregated and anonymized mobility data from [Veraset](https://www.veraset.com), made available through the Development Data Partnership, to examine how people's movement patterns across urban areas changed in response to the earthquakes. Focusing on 11 affected provinces in Türkiye, the study compared observed mobility patterns before, during, and after the earthquakes to identify when and where patterns departed from typical conditions.



## Challenge

Earthquakes can rapidly change how people use roads, neighborhoods, and public spaces. Understanding these changes requires more than an overall picture of population movements across the affected region. Emergency planners also need to understand differences in movement between locations and how those patterns develop over the following days.

Mobility data can help reveal these changes, but interpreting them requires care. For instance, increased activity near a school or shopping mall does not necessarily mean that the facility is operating normally. People may be passing through or gathering nearby. Similarly, fewer recorded observations may reflect power or network outages rather than fewer people being present.


<figure style="text-align: center;">
  <img src="leveraging-mobility-data-to-understand-movement-patterns-after-disasters_thumbnail.png" alt="Türkiye earthquakes thumbnail" style="max-width: 100%;">
<figcaption style="text-align: center; font-size: 0.9em; color: #555;">Credit: State Department photo by Ron Przysucha / Public Domain
</figcaption>
</figure>



## Solution

To study how the earthquakes in Türkiye affected urban mobility patterns, the Development Data Partnership used the Veraset Movement dataset, which contains anonymized mobile device location records. Each record includes location, time, and an anonymized device identifier.

The researchers defined three analysis periods: (i) a baseline period from January 2 to February 5, 2023; (ii) the event day, February 6; and (iii) a post-event period from February 7 to March 10. The team then divided the area of interest into hexagonal cells of about 0.74 km² each. For each day and each spatial area, the team calculated an Urban Space Usage Index: the share of all active users observed that day who visited that spatial area. This normalization reduced the influence of daily changes in the overall volume of data. The team used the same method described in the earlier blog post ‘[How Mobility Data Can Help Cities Prepare for Large Public Events](https://datapartnership.org/updates/how-mobility-data-can-help-cities-prepare-for-large-public-events/).’[^1]

After filtering out devices and spatial areas with too few daily observations, the dataset contained approximately 11 million observations from 1.19 million distinct device identifiers across 1,525 geographic areas. Coverage was concentrated in major urban centers and along main transportation corridors.

For the next step, the team calculated the average Urban Space Usage Index for each spatial unit during the baseline period. These averages were then used as a reference to calculate daily Z-scores throughout the study period. A Z-score indicates how much recorded mobility activity deviates from baseline conditions, with a positive score indicating higher-than-expected activity and a negative score indicating lower-than-expected activity.

The index increased sharply on February 6 and remained elevated in the following days, indicating changes in the relative distribution of observed activity. Deviations from the baseline grew over the following days, with the reported Z-score reaching close to 4 on February 9. This delayed response is consistent with the progressive mobilization of emergency services, delayed evacuations and ongoing humanitarian activities. The sharp increase in Z-scores coinciding with the earthquake strongly suggests that the observed disruptions in mobility are directly associated with the event. From around February 13, deviations gradually declined but remained slightly above baseline levels. Figure 1 shows that mobility activity increased noticeably in the days following the earthquakes, with Z-scores indicating substantial deviations from baseline conditions.


<figure style="text-align: center;">
  <img src="leveraging-mobility-data-to-understand-movement-patterns-after-disasters_figure1.png" alt="Türkiye earthquakes figure1" style="max-width: 100%;">
  <figcaption style="text-align: center; font-size: 0.9em; color: #555;">Figure 1: Z-score evolution across the study period. Activity peaks after the earthquakes.
</figcaption>
</figure>


Broken down by province, the results show Hatay and Adana recorded the strongest positive deviations in the earthquakes' immediate aftermath, while Adıyaman recorded activity below its pre-earthquake baseline. These differences did not consistently correspond to casualty severity, showing why mobility changes should not be treated as a direct measure of disaster damage.


Finally, to examine how activity varied across different types of places, the team combined the mobility data with OpenStreetMap data, accessed through Geofabrik. 
This part of the analysis focused on 10 major cities: Adana, Adiyaman, Antakya, Diyarbakir, Elazig, Gaziantep, Iskenderun, Kahramanmaras, Malatya, Sanliurfa.

Across these cities, local patterns differed substantially during the day of the event: İskenderun recorded a pronounced increase in industrial areas, Kahramanmaraş showed a particularly strong increase in commercial areas, and Gaziantep saw a sharp increase in construction. In general, activity near highways and airports also increased after the event. These patterns could reflect logistics operations, displacement, or temporary gatherings. They do not establish that industrial production or commercial activity increased.



## Impact

The analysis can support disaster response and urban resilience planning by showing where and when observed activity changes after a major shock. Following the February 2023 earthquakes, the sharp increase on the event day and the delayed peak over the following days were consistent with evacuations, rescue operations, and humanitarian response. Mobility data alone, however, cannot confirm the exact reasons for these movements.

The concentration of unusual activity in urban areas, transport corridors, and key service locations could help inform emergency logistics, transport and road management, shelter planning, healthcare access, and the allocation of response resources. Similar analyses could inform emergency planning after other major disasters.

These findings require careful interpretation. Smartphone-based observations may not represent the entire population, and power failures or network outages can reduce recorded activity in severely affected areas. Grouping observations into geographic cells can also obscure local differences. These limitations need to be considered when using the results to inform disaster response and urban resilience planning.


[^1]: The analysis divided Istanbul into hexagonal cells, spatial areas of analysis, of approximately 0.74 square kilometers. For each day and each spatial area, the team calculated an Urban Space Usage Index: the share of all active users observed that day who visited that spatial area. This normalization reduced the influence of daily changes in the overall volume of data.







