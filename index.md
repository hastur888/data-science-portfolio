# Data Science Portfolio

## About me

I am a postgraduate student in the **MSc in Data Science** programme at the **University of
Macau** (Hongkai Lin / 林鸿凯). My interests lie in turning messy, real-world data into clear
evidence: cleaning and reshaping raw records, exploring them from both a temporal and a spatial
angle, and communicating what the data can - and cannot - support. This site is where I document
that work as it develops.

---

## Technical skills

| Area | Skills and tools |
| --- | --- |
| **Languages** | Python, SQL (basic), Markdown |
| **Data analysis** | pandas, NumPy - loading, cleaning, reshaping, grouping and aggregation |
| **Visualization** | matplotlib, seaborn; geoplotlib for geospatial layers; chart design for clear communication |
| **Statistics / ML** | regression modelling, model evaluation (R², MSE), residual diagnostics, train/test validation |
| **Tools & workflow** | Jupyter Notebook, Anaconda, Git & GitHub, GitHub Pages |

---

## Project showcase

### Poaching in Tanzania: When and Where Do Incidents Cluster?

**Research question.** When and where do reported wildlife poaching incidents concentrate in
Tanzania, and what does the temporal and spatial pattern suggest for where anti-poaching effort
should be directed?

**Visualization**

![Reported poaching incidents in Tanzania by year, 2005-2015](images/incidents_by_year.png)

**What the findings show.** Using 268 reported incidents from 2005 to 2015, the analysis finds
that incidents are far from evenly distributed. Across time, two years dominate - 2012 and 2015,
with 46 incidents each - while 2014 records almost none. Combining all years reveals a seasonal
cycle: incidents peak sharply in January, show a secondary peak in July-August (Tanzania's dry
season, when thin vegetation makes detection easier), and fall to their lowest in
October-November. Spatially, incidents cluster in a western and south-western corridor rather
than being spread across the country, suggesting that a small number of areas account for a
disproportionate share of reported incidents.

The most important caveat is that the data record *reported* incidents, and the two date fields
are internally inconsistent (the median reporting delay is negative). The patterns should
therefore be read as patterns in **reporting and detection**, not necessarily in poaching
activity itself.

**Repository.** [data-science-project](https://github.com/hastur888/data-science-project)

**Status.** ✅ Completed

---

### Shelter status across California service areas

In plain language, this project asks who was counted outside shelter on a single night in California in 2024 and how the unsheltered share varied across local service areas. Among the 37 areas included, the share was 79.1% for Native American people counted and 58.4% for Black people counted. Areas with more listed beds per 100 people generally had a lower unsheltered share.

The workbooks report the number of people counted and the number of beds listed. They do not tell us which beds were vacant, who needed a particular type of bed, or whether a placement was offered. A count from one night cannot establish a supply-demand mismatch or evaluate how well a shelter policy was implemented.


**Question.** Among people counted on one night in 2024, how did the unsheltered share differ across groups? Did service areas with more beds per 100 counted people tend to have a lower unsheltered share?

![Unsheltered percentage for seven groups in the 37 retained California service areas](images/group-rates.png)

Across the retained areas, 79.1% of Native American people counted and 58.4% of Black people counted were unsheltered. Each bar uses the total for its own group. A larger group can consequently have a lower percentage but more people outside.

![Relationship between year-round beds per 100 people counted and the local unsheltered share](images/bed-supply.png)

**How to read the scatter plot.** Each dot is one California homelessness service area, also called a Continuum of Care. Moving right means more year-round beds per 100 people counted. Moving up means a larger percentage of people counted outside shelter. The downward pattern indicates that areas with more beds per 100 generally reported lower unsheltered shares (Spearman rank correlation: −0.92).

**What the data can tell us.** The figures describe a single night. The bed inventory counts beds in the system, including occupied beds. It gives no measure of who could access a bed, and the observed association cannot establish what adding beds would cause. Seven of 44 areas counted only people in shelter. Both figures use the 37 areas that also counted people outside shelter.

**My contribution.** I contributed the proposal and coordinated the original team project. This portfolio explains the team's sample definition and findings and provides a reproducible descriptive analysis. The project README credits the original statistical work.

**Status.** The two descriptive analyses shown here are complete.

[Explore the code, data sources and instructions on GitHub](https://github.com/hastur888/data-science-project/tree/main/california-shelter)

## Course assignments

- [Assignment 01 · Housing price modelling](https://github.com/hastur888/data-science-project/tree/main/assignment-01) compares regression models and reports holdout scores.
- [Assignment 02 · Automobile sales dashboard](https://github.com/hastur888/data-science-project/tree/main/assignment-02) shows the recession and yearly report views and a reproducible descriptive comparison.
 
## Declaration of AI usage

Parts of the content on this site were drafted with the assistance of an AI LLM, and are declared
in the course forum. All content was reviewed and verified by the author, who is responsible for
the final version.





