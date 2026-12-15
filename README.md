# SpendOptix · Discover Inventory

Interactive digital media inventory explorer built for the SpendOptix Product Owner take-home assignment. Enables media planners to filter, compare, and estimate reach across Indian OTT, CTV, App, and Web properties.

## Key Features
- **Data Cleaning & Deduplication:** Consolidated 30 raw CSV rows into 26 unique properties by merging cross-environment duplicates (*JioHotstar*, *ZEE5*, *JioTV+*, and *Aaj Tak*) and flagging CPM outliers (*SAMSUNG TV PLUS*) and low-India-footprint global apps (*Plex*, *Viki*, *Soda Reels*, *Fun Drama*, *MovieArk*).
- **Multi-Select Planner Filters:** Supports `OR` logic within filters and `AND` logic across Inventory (Platform, Media Type, Environment, Geography, Content Category, Language, Max CPM) and Audience (Affinity, Gender, Age, Household Income) dimensions.
- **Metro & Audience Splits:** Displays Top-8 Metro reach breakdowns, non-zero filtered reach estimates, and a property detail drawer documenting the estimation method and confidence level (*High / Medium / Low*) for every derived metric.
- **Planner Utilities:** Includes a 1-click Test Brief loader, natural-language brief parser, campaign budget/impressions estimator, and CSV export.

## How to Run
Open `index.html` directly in any modern web browser—no build step or login required.

