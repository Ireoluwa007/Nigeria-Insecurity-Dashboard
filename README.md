# Nigeria Insecurity Dashboard Report: A Spatiotemporal Analysis (1997-2025) and Forecast

## Executive Summary
This project provides a comprehensive spatiotemporal analysis of Nigeria's security landscape spanning 1997 through 2025, alongside a predictive risk forecast extending through December 2026. Synthesizing over 43,000 incident records and 129,000 total fatalities, the analysis tracks the evolving dynamics of conflict—from Boko Haram/ISWAP ideological insurgencies in the North East to high-frequency banditry and tactical kidnappings across the North West, North Central and South West regions.

**Page 1: Historical Insecurity Landscape: Spatial Density and Hotspots**
<br>
<img src="Nigeria%20Insecurity%20Dashboard%20Report%20(Page%201).png" alt="Historical Landscape" width="80%">

<br><br>

**Page 2: Conflict Anatomy: Regional Breakdown and Tactical Event Profiles**
<br>
<img src="Nigeria%20Insecurity%20Dashboard%20Report%20(Page%202).png" alt="Conflict Anatomy" width="80%">

<br><br>

**Page 3: Predictive Risk Modeling: Regional Volatility Forecast**
<br>
<img src="Nigeria%20Insecurity%20Dashboard%20Report%20(Page%203).png" alt="Predictive Risk Modeling" width="80%">

## Data Architecture, ETL Pipeline & Modeling Workflow
### Step 1: Raw Data Ingestion & Column Pruning (Excel)

Data Source: Extracted raw spatiotemporal conflict records (1997–2025) covering Nigeria from the Armed Conflict Location & Event Data Project (ACLED).

Column Pruning Logic: Dropped non-essential metadata columns (e.g., notes, source, source_scale, geo_precision, civilian targeting, associated_actor_1/2) to streamline memory usage and speed up Power BI visual processing. Retained 17 core operational variables and renamed some for clarity: event_id_cnty, event_date, year, disorder_type, event_type, sub_event_type, actor1, actor 2, interaction, time_precision, admin1 (state), admin2 (LGA),  location (town), latitude, longitude, geo_precision and fatalities.

### Step 2: Data Transformation & DAX Modeling (Power BI)

Power Query Cleaning: Imported the pruned dataset into Power BI, standardized LGA and State key strings to reconcile spelling inconsistencies across years, addressed missing geocoded coordinates, and built a dedicated Dim_Date dimension table linked via a 1:Many relationship to enable accurate time-series modeling.

DAX Implementation: Engineered custom DAX measures, calculated columns, and field parameters to power interactive visuals, dynamic titles, and multi-regional drill-downs. Below are a few selected examples showcasing the logic behind the dashboard's analytical engine (a subset of the full DAX model created in Power BI):

Severity Index: Measures fatality density per attack incident to evaluate event severity across regions.

<details>
<summary><b>Click to expand DAX Calculated Column: Severity Rating (<code>Severity Rating</code>)</b></summary>

<br>

```sql

Severity Rating = DIVIDE([Total Fatalities],[Incident Count])

```
</details>

Geopolitical Zone: Maps Nigeria's 36 states and the Federal Capital Territory into 6 distinct geopolitical zones for macro-level regional analysis.

<details>
<summary><b>Click to expand DAX Calculated Column: Geopolitical Zone (<code>Geopolitical Zone</code>)</b></summary>

<br>

```sql
Geopolitical Zone = 
SWITCH(
    TRUE(),
    'ACLED Data_2026-06-18 (2)'[State] IN {"Lagos","Ogun","Oyo","Osun","Ondo","Ekiti"}, "South West",
    'ACLED Data_2026-06-18 (2)'[State] IN {"Rivers","Bayelsa","Delta","Edo","Akwa Ibom","Cross River"}, "South South",
    'ACLED Data_2026-06-18 (2)'[State] IN {"Anambra","Imo","Abia","Enugu","Ebonyi"}, "South East",
    'ACLED Data_2026-06-18 (2)'[State] IN {"Kano","Katsina","Sokoto","Zamfara","Kebbi","Jigawa","Kaduna"}, "North West",
    'ACLED Data_2026-06-18 (2)'[State] IN {"Borno","Yobe","Adamawa","Taraba","Bauchi","Gombe"}, "North East",
    'ACLED Data_2026-06-18 (2)'[State] IN {"Benue","Kogi","Kwara","Nasarawa","Niger","Plateau","Federal Capital Territory"}, "North Central",
    "Unknown"
)

```
</details>

Dynamic Title Formatting: Updates visual cards dynamically based on user slicer selection.

<details>
<summary><b>Click to expand DAX Calculated Column: Sort Metric (<code>Sort Metric</code>)</b></summary>

<br>

```sql
Sort Metric = {
    ("Incident Count", NAMEOF('ACLED Data_2026-06-18 (2)'[Incident Count]), 0),
    ("Total Fatalities", NAMEOF('ACLED Data_2026-06-18 (2)'[Total Fatalities]), 1)
}

```
</details>

### Step 3: Spatiotemporal Forecasting via Claude AI

To build the July 2025 – December 2026 volatility forecast, quarterly conflict acceleration signals were modeled in Python using Claude AI to prototype exponential decay and spatial contagion functions.

<details>
<summary><b>Click to view the AI prompt used to generate the Nigeria LGA Conflict Risk Scoring Model </b></summary>

<br>

```text

Conflict Risk Scoring Model

You are building a predictive conflict risk scoring model for Nigeria using ACLED event-level data. The output is a scored Excel file — one row per LGA — ready for Power BI import.

# Input data
Full ACLED Nigeria export, all six event types (Battles, Violence against civilians, Explosions/Remote violence, Riots, Protests, Strategic developments). Required columns: event_date, year, event_type, actor1, admin1 (State), admin2 (LGA), latitude, longitude, fatalities.

Spatial unit
Score at LGA level. Compute centroids as median lat/lon per LGA. Create a composite key LGA_State_Key = "LGA | State" to handle duplicate LGA names across states. Add a Geopolitical_Zone column mapping all 36 states to their zones (NE, NW, NC, SW, SS, SE).

Time windows

Training baseline: January 2017 – March 2025 (96 months)
Predictive testing: April – June 2025 (3 months)

Weighting scheme
Apply three multiplicative weights to every event:

Exponential decay (training window only): 0.5 ^ (months_before_March2025 / 18)

Actor type multiplier: Insurgent (Boko Haram, ISWAP, Lakurawa) = 1.0 · Bandit/Unidentified = 1.2 · Communal/Fulani/Herder = 1.1 · State forces = 0.8 · Other = 0.8

Event type multiplier: Battles = 1.3 · Violence against civilians = 1.2 · Explosions = 1.2 · Riots = 0.9 · Strategic developments = 0.7 · Protests = 0.5

Combined weight = decay × actor × event_type. Testing window events use actor and event type weights only — no decay.

Baseline and velocity
Per LGA, sum combined weights across the training window to get Decay_Weighted_Hist_Incidents and Decay_Weighted_Hist_Fatalities. Divide by 96 for monthly rates, multiply by 3 for expected Q2 2025 counts. Compute weighted actuals from the testing window the same way. Velocity = actual minus expected, floored at 15% of expected (not zero) — this persistence floor keeps historically active LGAs off true Baseline even when Q2 2025 was quiet.

Scoring
Normalise both velocity components (incidents and fatalities) to 0–100 relative to the national maximum. Composite score = (0.4 × normalised incident score) + (0.6 × normalised fatality score).

Spatial contagion
For each LGA, compute inverse-distance-weighted average score of all neighbours within 100km (convert degrees to km using 111km/degree lat, 111×cos(9°) km/degree lon). Final score = (0.70 × own score) + (0.30 × neighbour average). Round to one decimal.

Risk tiers
Calibrate thresholds to the empirical score distribution of your specific dataset — do not use fixed thresholds like 25/50/75 if the maximum score is below 75. Suggested approach: Critical = top 0.5% of LGAs, High = top 2%, Elevated = top 5%, Moderate = any score above the persistence floor, Baseline = floor only (zero historical activity).

Output columns
LGA_State_Key, LGA, State, Geopolitical_Zone, Latitude, Longitude, Decay_Weighted_Hist_Incidents, Decay_Weighted_Hist_Fatalities, Monthly_Rate_Incidents, Monthly_Rate_Fatalities, Expected_Incidents_Q2_2025, Expected_Fatalities_Q2_2025, Actual_Incidents_Q2_2025, Actual_Fatalities_Q2_2025, Persistence_Floor_Incidents, Persistence_Floor_Fatalities, Incident_Velocity, Fatality_Velocity, Normalised_Incident_Score, Normalised_Fatality_Score, Pre_Spatial_Score, Post_Spatial_Score, Final_Risk_Score, Risk_Tier. Sort descending by Final_Risk_Score.

```
</details>

## Stakeholder Insights (Data & Research Findings)

Using the trends and information derived via the analysis of the metadata, alongside personal research findings (via newspaper articles and journals) that provided context beyond the numbers recorded by the ACLED, the following insights were produced to assist key stakeholders:

### Changing Character & Scale (1997–2025)
Battles/Protests (1997–2007) → Violence-against-civilians spike (2008–2010) → Explosions/Remote violence phase (2011–2017) → Dispersed, high-frequency Battles and Protests, consistent with banditry/kidnapping (2018–2025).
Riots held a small, consistent share across all years. 
Protests increased (a bump around 2004/2005, and a sustained rise from 2019–2024)

### Areas Most Attacked.
The NorthEast accounts for majority of countrywide fatalities due to ideological insurgencies driven by groups like Boko Haram and ISWAP.
The NorthWest and North Central zones are defined by vast, ungoverned spaces like dense forests, coupled with low local administrative presence, making them breeding grounds for Banditry networks to stage raids and retreat into hiding.

### Next Possible Attack Areas
The North (NE, NW, NC) still has high forecasted security risks. With Guma and Gwoza LGAs taking lead.

The SouthWest recorded the lowest historical fatalities (4,379), but recent shifts show criminal networks pushing into these territories (May 2026 attack in Oriire LGA, Oyo State, which led to mass abductions and the killing of Mr. Michael Oyedokun). Marking a trend where rural parts of Oyo, Ekiti, and Ondo are becoming high-risk zones for tactical kidnapping operations due to their dense forest borders.

State forces target deep forest bases, causing criminal groups to move toward the edges of urban hubs. The borders of Abuja and Kaduna State remain critical attack points where residential communities and commuters face persistent ambush risks.

The border corridors linking Sokoto, Kebbi, Niger, and Kwara states with Benin and Niger are experiencing an activity increase, with regional jihadist groups (like JNIM) pushing southward from the Sahel, transforming these quiet spaces into new operational fronts.

### Recommendations

1. Community-Led Intelligence Frameworks: Top predicted hotspots (Guma|Benue, Gwoza|Borno, etc.) cluster in rural, under-governed LGAs where attacks go undetected until severe. Recommend funding community policing there first, prioritized by risk score.
2. Border & Forest Technology (In-Progress): Several top hotspots sit on border corridors, and the Oyo attack shows a real blind spot. Recommend piloting drone/satellite monitoring in flagged LGAs now, extending to adjacent forest corridors as a judgment call informed by the Oyo miss.
3. Decentralized Tactical Command Centers: Top hotspots span non-adjacent states (Borno, Zamfara, Katsina, Plateau, Kogi, Benue), suggesting no single response hub works. Recommend LGA-level rapid-response units, sequenced by risk ranking which will improve response time.
4. Kill-the-Profit (Hostage Protocol): ACLED doesn't track hostage or financial-network outcomes. Standard operating procedure: prioritize victim safety, then freeze assets/track via NIN-SIM.






