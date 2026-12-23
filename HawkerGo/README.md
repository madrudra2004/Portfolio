<p align="center">
  <img src="../assets/DS608_HawkerGO.png" alt="Project Banner" width="100%">
</p>

# Singapore Hawker Centre Closure & Alternative Finder

> An interactive Streamlit dashboard that turns public NEA closure data into a tool for planning hawker centre visits and finding open alternatives nearby.

**Group repository:** [HawkerGO_DS608_project](https://github.com/madhurima2904/HawkerGO_DS608_project)

**Tech stack:** Python, Pandas, Plotly, Streamlit, Google Colab, GeoJSON

## Project Context

This project was completed as part of DS608: Data Analytics for Economics in a group of 3 students. My main contributions were data preparation and the core dashboard page, with particular responsibility for cleaning the NEA hawker centre closure dataset (123 centres, 27 fields) and building the Explore Hawkers page. I also contributed to linking hawker centres to nearby MRT stations, precomputing walking distances to speed up the app, helped prepare the final presentation, and reviewed the GitHub repository to ensure that the project was clearly documented and reproducible.

## My Contributions

1. **Data cleaning:** Cleaned and processed the raw NEA closure dataset (123 hawker centres, 27 fields) for use across the dashboard (`wrangle.py`).
2. **Spatial joins:** Joined hawker centre GeoJSON and LTA MRT station exit data on coordinates to link each centre to its nearest MRT station (`hawker_centres_final.csv`).
3. **Performance:** Precomputed the walking-distance matrix so the page loads quickly without recalculating distances on each visit (`precompute_walk.py`).
4. **Dashboard page:** Built the first page of the HawkerGo Streamlit dashboard, letting users explore each centre's scheduled closure status, location, and stall counts (`1_Explore_Hawkers`).
5. **Nearby alternatives:** Added a feature that uses the precomputed walking-distance matrix to suggest open hawker centres near a closed one.


## Screenshots
![Dashboard page](Dashboard_Page.png)
![Interactive Map and Alternate Stall Finder](Interactive_Map.png)

## What I Learned

- :classical_building: **Government data is cleaner than the real world.** The NEA dataset came pre-cleaned, so there was little preprocessing. I know real-world data is rarely this tidy, so I'm going in with that expectation next time.
- :ramen: :bus: **The dashboard only covers NEA-managed centres.** Malls, food courts, and bus lines are the next step, so the tool can cover more of where people actually eat and travel.
- :earth_asia: **First time working with spatial data.** Joining GeoJSON and MRT coordinates was new territory, and it showed me how much spatial work depends on getting the details right.