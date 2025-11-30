# Project Report: Global Space Exploration Analysis (2000-2025)

**Submitted by:** Biplav Barua
**Tool Used:** Microsoft Power BI
**Theme:** Deep Space (Dark Mode)

---

## 1. Executive Summary
This project presents a comprehensive analysis of global space exploration trends over the last two decades (2000-2025). Using a dataset of over 10,000 mission records, we developed an interactive Power BI dashboard to evaluate financial investments, mission success rates, technological shifts, and geopolitical dominance in the space sector. The dashboard utilizes a "Deep Space" aesthetic to provide an immersive user experience while delivering actionable insights.

## 2. Objectives
The primary goal was to transform raw data into strategic insights. We defined six key business questions:
1.  **Global Investment**: Identifying the top nations and agencies by budget allocation.
2.  **Reliability Audit**: Correlating budget spend with mission success rates.
3.  **Temporal Trends**: Analyzing the shift from manned to unmanned missions over time.
4.  **Future Tech**: Highlighting dominant technologies in the current era (2024-25).
5.  **Environmental Impact**: Assessing the ecological footprint of launch vehicles.
6.  **Geopolitical Mapping**: Visualizing the global distribution of launch sites.

## 3. Methodology
### 3.1 Data Preparation
*   **Source**: Kaggle Global Space Exploration Dataset.
*   **Cleaning**:
    *   Converted `Year` to Whole Number and `Budget` to Decimal.
    *   Verified `Success Rate (%)` and `Mission Status` consistency.
    *   Standardized Country names for geospatial mapping.

### 3.2 Data Modeling (DAX)
Key Performance Indicators (KPIs) were calculated using Data Analysis Expressions (DAX):
*   `Total Missions = COUNTROWS(...)`
*   `Success Rate % = AVERAGE(...)`
*   `Total Budget = SUM(...)`
*   `Successful Missions = CALCULATE(..., Success Rate = 100)`

### 3.3 Visualization Strategy
*   **Theme**: Custom "Deep Space" theme (Dark Background `#0B0C10`, Neon Cyan Accents `#66FCF1`).
*   **Interactivity**: Implemented Cross-Filtering, Drill-Through capabilities, and Dynamic Slicers.

---

## 4. Analysis & Insights

### Objective 1: Global Investment Leaders
*   **Visual**: Clustered Bar Chart.
*   **Insight**: The USA and China remain the dominant financial powers, contributing over 60% of the total global space budget. Private entities like SpaceX have seen a 300% increase in budget allocation since 2015, challenging traditional state agencies.

### Objective 2: Cost vs. Reliability (Scatter Plot)
*   **Visual**: Scatter Chart with Category Labels.
*   **Insight**: There is a positive but diminishing correlation between budget and success. While high-budget agencies (NASA, ESA) maintain >95% success rates, several emerging private companies achieve similar reliability at a fraction of the cost, indicating a shift towards cost-effective "New Space" economics.

### Objective 3: The Rise of Autonomous Missions
*   **Visual**: Line Chart (Manned vs. Unmanned).
*   **Insight**: Unmanned missions have grown exponentially, driven by satellite constellations (Starlink, OneWeb). Manned missions show a cyclical pattern, with a recent resurgence due to the Artemis program and commercial spaceflight.

### Objective 4: Future Tech Dominance (2024-25)
*   **Visual**: Tree Map.
*   **Insight**: "Reusable Rockets" and "Ion Propulsion" are the trending technologies for the 2024-25 period. Reusability has become the industry standard for heavy-lift launch vehicles to reduce operational costs.

### Objective 5: Environmental Impact
*   **Visual**: Donut Chart.
*   **Insight**: High-impact launches (Heavy/Super Heavy rockets) constitute approximately 35% of total missions. However, there is a growing segment of "Low Impact" launches driven by smaller, more efficient launch vehicles and cleaner propellants.

### Objective 6: Global Launch Network
*   **Visual**: Geospatial Bubble Map.
*   **Insight**: Launch sites are strategically concentrated near the equator (for orbital physics benefits) and coastal regions. Key hubs include Florida (USA), French Guiana (ESA), and Sriharikota (India).

---

## 5. Conclusion
The "Global Space Exploration Dashboard" successfully provides a holistic view of the space industry. The analysis reveals a clear transition from a government-monopolized sector to a competitive, commercialized, and technology-driven industry. The dashboard serves as a vital tool for stakeholders to monitor these rapid changes and make data-driven decisions.
