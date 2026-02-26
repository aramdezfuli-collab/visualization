# Data Visualization

## Assignment 3: Final Project

### Requirements:
- We will finish this class by giving you the chance to use what you have learned in a practical context, by creating data visualizations from raw data. 
- Choose a dataset of interest from the [City of Toronto’s Open Data Portal](https://www.toronto.ca/city-government/data-research-maps/open-data/) or [Ontario’s Open Data Catalogue](https://data.ontario.ca/). 
I chose 'Ontario Road Safety Annual Report' from Ontario’s Open Data Catalogue. It provide motor vehicle collision statistics. The Ontario Road Safety Annual Report (ORSAR) is a comprehensive record of road safety statistics. The primary source of data is collision reports provided by police services.
Link: https://data.ontario.ca/dataset/ontario-road-safety-annual-report
In particular I used data file of 'Table 2.15: Putting People In Context' from chapter 2.
- Using Python and one other data visualization software (Excel or free alternative, Tableau Public, any other tool you prefer), create two distinct visualizations from your dataset of choice.  

Visualization 1: “Long-Term Trends in Road Fatalities in Ontario (1988–2016)”
- For each visualization, describe and justify: 
    > What software did you use to create your data visualization?
    I used Python with the Seaborn and Matplotlib libraries to create a static 2×2 line chart dashboard. These libraries provide precise control over plotting, styling, and layout, making them suitable for academic and technical visualizations.
    
    > Who is your intended audience? 
    Policy makers, Ministry of Transportation staff, and public health officials, who need clear insights into road safety trends over time. 
    
    > What information or message are you trying to convey with your visualization? 
    The visualization shows how fatalities and injuries have changed over time, both as absolute numbers and rates per 100,000 population, highlighting trends relative to population growth.
    
    > What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots? 
    - Line charts with markers display temporal trends.
    - 2×2 layout allows comparison between fatalities vs. injuries, and numbers vs. rates.
    - Color selection uses a colorblind-friendly palette to differentiate metrics.
    - Axis formatting: Y-axes show commas for large numbers, X-axis displays all years clearly.
    - Titles and labels make each subplot self-explanatory.
    
    > How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization? 
    All plots were generated from Python code using a structured CSV dataset, so anyone with the same data and code can reproduce the visualizations exactly.

    > How did you ensure that your data visualization is accessible?  
    Colorblind-friendly palette and markers ensure trends are visible even in grayscale. 
    Clear axis labels and tick formatting support readability.

    > Who are the individuals and communities who might be impacted by your visualization?  
    - Government agencies and policy makers can use the visualization to inform road safety policies.
    - Public health officials can target interventions.
    - General public benefits indirectly through improved safety measures

    > How did you choose which features of your chosen dataset to include or exclude from your visualization? 
    - Included: Number killed/injured and rates per 100,000 population over time.
    - Excluded: Additional variables not directly relevant to trends or not possible to fit within the allowed time/effort for thsi assignment (e.g., region/cities, driving condition, demographics).
    
    > What ‘underwater labour’ contributed to your final data visualization product?
    Cleaning and structuring the dataset, formatting axes, selecting colors, arranging subplots, and applying markers and line widths for clarity.

Visualization 2 NEW: “Interactive Long-Term Trends in Road Fatalities in Ontario (1988–2016)”
- For each visualization, describe and justify: 
    > What software did you use to create your data visualization?
    I used Microsoft Excel to create Pivot Tables and Pivot Charts. Excel was selected to demonstrate the use of a widely accessible, non-programming tool suitable for policy and administrative environments.

    > Who is your intended audience? 
    Same as the static visualization: policy makers, Ministry of Transportation staff, and public health officials. Interactivity supports in-depth exploration.

    > What information or message are you trying to convey with your visualization? 
    This visualization highlights changes in road fatalities and injuries over time, presented both in absolute numbers and rates per 100,000 population. The Pivot structure enables users to identify long-term trends, structural shifts, and potential anomalies through interactive filtering and grouping.

    > What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots? 
    - 2×1 layout to improve clarity and reduce cognitive overload.
    - Interactive Pivot functionality, allowing users to filter or emphasize specific measures directly from the chart.
    - Consistent axis formatting, including comma separators for large numbers and one decimal place for rates to improve readability=
    - Subtle gridlines to guide interpretation without cluttering the visual space.
    - Clear and descriptive chart titles and axis labels to ensure interpretability without external explanation.
    
    > How did you ensure that your data visualizations are reproducible?
    The Pivot Tables are directly generated from a structured dataset. As long as the same dataset is used, Excel’s Pivot functionality produces consistent and replicable results. The file structure and steps are documented to allow replication.
    
    > How did you ensure that your data visualization is accessible? 
    Accessibility considerations included increasing font size for readability, using high-contrast and colorblind-friendly color selections, and minimizing visual clutter. Excel formatting options also allow future adjustments to colors or text styles if needed for specific audiences.
    
    > Who are the individuals and communities who might be impacted by your visualization?
    Policymakers and public health officials may use these insights to inform road safety strategies and prevention initiatives. Analysts and researchers may further explore specific time periods or rate patterns. Ultimately, communities affected by road collisions may benefit indirectly through evidence-informed policy decisions.
    
    > How did you choose which features of your chosen dataset to include or exclude from your visualization? 
    Included: Fatality numbers, injury numbers, and rates.
    Excluded: Other variables that could clutter the dashboard, focusing on trends over time.
    
    > What ‘underwater labour’ contributed to your final data visualization product
    Preparatory work included data cleaning, restructuring into analysis-ready format, verifying rate calculations, configuring Pivot Tables, labeling charts, formatting axes, optimizing layout, and exporting files in multiple formats (.xlsx, .png, .pdf) for submission.

- This assignment is intentionally open-ended - you are free to create static or dynamic data visualizations, maps, or whatever form of data visualization you think best communicates your information to your audience of choice! 
- Total word count should not exceed **(as a maximum) 1000 words** 
 
### Why am I doing this assignment?:  
- This ongoing assignment ensures active participation in the course, and assesses the learning outcomes: 
* Create and customize data visualizations from start to finish in Python
* Apply general design principles to create accessible and equitable data visualizations
* Use data visualization to tell a story  
- This would be a great project to include in your GitHub Portfolio – put in the effort to make it something worthy of showing prospective employers!

### Rubric:

| Component         | Scoring  | Requirement                                                                 |
|-------------------|----------|-----------------------------------------------------------------------------|
| Data Visualizations | Complete/Incomplete | - Data visualizations are distinct from each other<br>- Data visualizations are clearly identified<br>- Different sources/rationales (text with two images of data, if visualizations are labeled)<br>- High-quality visuals (high resolution and clear data)<br>- Data visualizations follow best practices of accessibility |
| Written Explanations | Complete/Incomplete | - All questions from assignment description are answered for each visualization<br>- Explanations are supported by course content or scholarly sources, where needed |
| Code              | Complete/Incomplete | - All code is included as an appendix with your final submissions<br>- Code is clearly commented and reproducible |

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 02/23/2026`
* The branch name for your repo should be: `assignment-3`
* What to submit for this assignment:
    * A folder/directory containing:
        * This file (assignment_3.md)
        * Two data visualizations 
        * Two markdown files for each both visualizations with their written descriptions.
        * Link to your dataset of choice.
        * Complete and commented code as an appendix (for your visualization made with Python, and for the other, if relevant) 
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/visualization/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-3`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via our Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
