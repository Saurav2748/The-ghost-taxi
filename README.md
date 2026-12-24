# Operation Paris — The Ghost Taxi
A taxi-data analysis project based on the Operation Paris machine-learning task. The goal is to inspect and clean the taxi records, look for repeated meetings between taxis, and predict how far each taxi will travel in the following hour.
## What the project does
- Data cleaning: checks missing values, duplicate records, timestamps, distance units and unusual measurements. Original values are kept where possible, and corrected values are stored in separate columns.
- Exploratory analysis: looks at daily and hourly activity, zones, shift lengths and the unusual drop in activity on 13 February.
- Network search: finds pairs of taxis that meet in the same zone at the same time, with both taxis stopped for at least 10 minutes. A pair is treated as a repeated pattern when it appears at the same zone and clock hour on at least four different training dates.
- Distance prediction: builds features from the current record and the taxi's earlier records, then compares models using a chronological validation split.
