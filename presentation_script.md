# Presentation Script & Viva Defense Guide

**Time Limit:** ~5 Minutes
**Tone:** Professional, Confident, Analytical

---

## Part 1: The Presentation Script

### Slide 1: Title Slide
"Good morning/afternoon everyone. My name is Biplav Barua, and today I will be presenting my analysis on **Global Space Exploration Trends (2000-2025)**. I have developed an interactive Power BI dashboard to visualize the financial, operational, and technological shifts in the space industry over the last two decades."

### Slide 2: Project Objectives
"The primary goal of this project was to answer six critical business questions:
1.  Who are the biggest financial investors in space?
2.  Does money guarantee mission success?
3.  How is the industry shifting towards autonomous technology?
4.  What are the dominant technologies of the future?
5.  What is the environmental footprint of these missions?
6.  Where are the global launch hubs located?"

### Slide 3: The Dashboard (Overview)
"Here is the full view of my dashboard. As you can see, I’ve used a 'Deep Space' dark theme to align with the subject matter. The dashboard is fully interactive—clicking on any country or year filters the entire view dynamically."

### Slide 4: Key Insights (Financial & Operational)
"Starting with the **Global Investment Analysis** (Top Left), we see that the USA and China are the clear leaders. However, my **Cost vs. Reliability Scatter Plot** (Bottom Left) reveals an interesting trend: private companies are achieving high success rates with significantly lower budgets compared to traditional state agencies, proving the efficiency of the 'New Space' economy."

### Slide 5: Key Insights (Technological)
"Moving to the center, the **Line Chart** shows a massive exponential growth in Unmanned missions, driven largely by satellite constellations like Starlink. My **Tree Map** further confirms that 'Reusable Rockets' are the dominant technology of 2024-25, becoming the industry standard for cost reduction."

### Slide 6: Conclusion
"In conclusion, my analysis shows that the space industry is undergoing a paradigm shift—from government-led exploration to a commercial, competitive, and highly efficient sector. This dashboard serves as a powerful tool to monitor these rapid changes. Thank you, and I am now open to questions."

---

## Part 2: Viva Voce (Q&A Defense)

**Q1: Why did you choose Power BI over Excel or Python?**
*   **Answer**: "While Python is great for data cleaning and Excel for tabular data, Power BI offers superior **interactive visualization** capabilities. Features like Cross-Filtering, Drill-Through, and dynamic Slicers allow stakeholders to explore the data themselves, which isn't possible in static Excel charts."

**Q2: How did you handle missing data in the dataset?**
*   **Answer**: "I used Power Query to profile the data. For missing numerical values like 'Budget', I either filtered them out if they were insignificant or used the average of that specific agency to fill the gaps. For categorical data, I labeled them as 'Unknown' to maintain data integrity."

**Q3: Explain the DAX formula you used for 'Success Rate'.**
*   **Answer**: "I used a measure: `Success Rate % = AVERAGE('Dataset'[Success Rate])`. I chose a Measure instead of a Calculated Column because Measures are dynamic—they recalculate instantly based on the filters applied (like Year or Country), whereas Calculated Columns are static."

**Q4: What is the difference between 'Manned' and 'Unmanned' missions in your trend analysis?**
*   **Answer**: "Manned missions involve human crew, while Unmanned missions include satellites and probes. My analysis shows Unmanned missions are growing exponentially due to the demand for global internet and earth observation, whereas Manned missions remain rare and cyclical."

**Q5: How did you create the 'Deep Space' theme?**
*   **Answer**: "I customized the JSON theme file settings, setting the background to `#0B0C10` and using a high-contrast Neon Cyan (`#66FCF1`) for data points. I also used semi-transparent backgrounds for visuals to allow the theme to blend in without reducing readability."

**Q6: What was the most challenging part of this project?**
*   **Answer**: "The most challenging part was harmonizing the data types in Power Query, specifically converting the 'Budget' column from text to decimal, as it contained currency symbols. I also had to ensure the 'Launch Vehicle' names were consistent to accurately categorize the technologies."
