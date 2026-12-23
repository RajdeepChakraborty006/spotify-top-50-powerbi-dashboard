# Spotify Top 50 Worldwide – Power BI Dashboard

## 1. Dashboard Overview

This project presents an interactive Power BI dashboard built using Spotify's Top 50 Worldwide chart dataset. The dashboard explores song popularity, artist performance, chart positions, album types, song duration, and other characteristics of tracks appearing in the global Spotify Top 50 chart.

The main objective is to transform raw chart data into meaningful visual insights through interactive reports and visualizations.

The dashboard is divided into three main views:

- **Overview:** Provides a general picture of the Spotify Top 50 dataset through key metrics and visualizations.
- **Artist Analysis:** Allows users to explore individual artists, their chart appearances, song performance, and other characteristics.
- **Song Analysis:** Focuses on individual tracks and provides information about their popularity, chart performance, and song attributes.

The dashboard uses a dark Spotify-inspired theme with green accents to maintain a consistent visual identity.

## 2. Key Metrics

The dashboard uses several DAX measures to analyse the dataset.

Some of the important metrics include:

- **Total Songs:** Total number of chart records in the dataset.
- **Distinct Songs:** Number of unique songs.
- **Distinct Artists:** Number of unique artists represented in the dataset.
- **Average Popularity:** Average Spotify popularity score of the songs.
- **Maximum Popularity:** Highest popularity score recorded.
- **Minimum Popularity:** Lowest popularity score recorded.
- **Average Duration:** Average duration of songs in minutes.
- **Explicit Songs:** Number of chart records classified as explicit.
- **Non-Explicit Songs:** Number of chart records classified as non-explicit.
- **Percentage of Explicit Songs:** Share of explicit song records in the dataset.
- **Average Position:** Average chart position of the songs.
- **Position 1 Songs:** Number of chart records where a song reached the first position.

Additional artist-level and year-level measures are used to provide more detailed comparisons.

## 3. Power BI Questions Solved

The dashboard aims to answer several questions about Spotify's worldwide chart data.

- How many songs and artists are represented in the dataset?
- What is the average popularity of songs appearing in the Top 50?
- Which songs and artists have achieved the first position?
- How does song popularity vary across the dataset?
- How are chart appearances distributed across different album types?
- How do explicit and non-explicit songs compare in terms of popularity?
- How does song duration relate to popularity?
- How can the performance of an individual artist be explored?
- What information is available about an individual song?
- How can users examine chart data across different dates?

## 4. Dashboard Views and Features

### A. Overview Page

The Overview page provides a general summary of the Spotify Top 50 Worldwide dataset.

It combines important metrics with visualizations to help users understand the overall characteristics of the chart.

Key features include:

- Summary cards displaying important dataset metrics.
- Visualizations showing song and artist performance.
- Analysis of popularity and chart-related information.
- Comparisons involving album types and explicit content.
- Date-based analysis of chart records.
- Interactive filtering to explore different parts of the dataset.
  
<img width="1117" height="626" alt="image" src="https://github.com/user-attachments/assets/d25ac58b-1c0c-4d89-b3eb-37699db517f2" />
<img width="1122" height="630" alt="image" src="https://github.com/user-attachments/assets/c6faa310-2282-45b0-b54d-5cacdb525931" />



### B. Artist Analysis Page

The Artist Analysis page focuses on the performance and characteristics of individual artists.

Users can select an artist through the artist slicer and explore the corresponding information.

Key features include:

- An interactive artist slicer with search functionality.
- Analysis of chart appearances across different album types.
- Comparison of song duration and popularity.
- Explicit versus non-explicit popularity comparison.
- A detailed song catalogue containing information about the selected artist's tracks.

This page makes it easier to examine an artist's presence and performance within the dataset without relying only on overall statistics.


<img width="1126" height="626" alt="image" src="https://github.com/user-attachments/assets/b767d753-7108-4440-849d-934630e5513d" />

<img width="1122" height="619" alt="image" src="https://github.com/user-attachments/assets/053ba274-4fe5-4ec0-aa90-c94764e8666d" />


### C. Song Analysis Page

The Song Analysis page focuses on individual songs and their characteristics.

Users can select a song through the song slicer to explore its available information.

Key features include:

- An interactive song slicer with search functionality.
- Popularity-related analysis.
- Information about the selected song's artist and album type.
- Release date and duration details.
- Explicit-content classification.
- Chart-related information wherever applicable.

The page provides a more focused view of individual tracks rather than repeating the overall KPIs displayed on the Overview page.

<img width="1130" height="619" alt="image" src="https://github.com/user-attachments/assets/c8ffae6b-fdf3-4d20-97c0-86b089ed119a" />


## 5. Data Schema

The dashboard uses the `spotify-top-50-world(1).csv` dataset.

The dataset contains **27,800 records and 11 columns**, covering the period from **18 May 2023 to 27 November 2024**.

The dataset contains 556 distinct chart dates, with 50 chart entries recorded for each date.

The columns are:

- **date:** Date on which the chart record was collected.
- **position:** Position of the song in the Spotify Top 50 chart.
- **song:** Name of the song.
- **artist:** Name of the artist associated with the song.
- **popularity:** Spotify popularity score of the song, measured on a scale of 0 to 100.
- **duration_ms:** Duration of the song in milliseconds.
- **album_type:** Type of release associated with the song, such as an album, single, or compilation.
- **total_tracks:** Total number of tracks in the associated release.
- **release_date:** Original release date of the song or associated release, as provided in the dataset.
- **is_explicit:** Indicates whether the song is classified as explicit.
- **album_cover_url:** URL of the album cover image.

## 6. Key Visualizations

The dashboard uses different visual types to present information clearly and avoid relying on a single type of chart.

Important visualizations include:

- **KPI Cards:** Display important summary metrics such as total songs, distinct artists, and average popularity.
- **Bar and Column Charts:** Compare values across categories such as artists and album types.
- **Line Charts:** Display changes in metrics across time.
- **Scatter Chart:** Helps examine the relationship between song duration and popularity, with chart position available as additional information.
- **Gauge Chart:** Presents a selected popularity metric against its minimum and maximum values.
- **Donut Chart:** Used to represent categorical proportions where applicable.
- **Tables:** Display detailed song and artist information in an organised format.
- **Slicers:** Allow users to interactively filter the dashboard by artist, song, and other available fields.

## 7. Main Observations

The dataset provides several useful observations about the structure of Spotify's worldwide chart.

- The dataset contains 27,800 chart records across 556 distinct dates.
- Each recorded date contains 50 chart entries, corresponding to the Top 50 chart format.
- There are 343 distinct artists represented in the dataset.
- A substantial number of artists have only one distinct song represented in the dataset. Therefore, chart appearances should not automatically be interpreted as the number of different songs released by an artist.
- The same song can appear repeatedly across different chart dates. This means total chart records and distinct songs represent two different things.
- Spotify popularity and chart position measure different aspects of a song. Popularity is a Spotify-provided score, while chart position represents its ranking within the Top 50 on a particular date.
- The dataset includes both explicit and non-explicit tracks, allowing comparisons based on content classification.
- The presence of release dates, album types, and duration information makes it possible to explore songs beyond their chart positions.

## 8. Strengths of the Dashboard

- **Interactive Analysis:** Users can explore the dataset through slicers and filters instead of viewing only static charts.
- **Multiple Dashboard Views:** Separate Overview, Artist Analysis, and Song Analysis pages provide different levels of detail.
- **Variety of Visualizations:** Different chart types are used to present comparisons, relationships, trends, and detailed information.
- **DAX-Based Calculations:** Measures provide dynamic calculations that respond to user selections and filters.
- **Detailed Information:** Tables allow users to examine individual songs and their characteristics.
- **Consistent Design:** A Spotify-inspired dark theme and green accents create a consistent appearance across the dashboard.
- **Focused Layout:** The separate pages help prevent the Overview page from becoming overloaded with detailed information.

## 9. Areas for Improvement

Although the dashboard provides several useful insights, there are opportunities to improve it further.

- **More Historical Data:** Adding data from additional years would make long-term comparisons more meaningful.
- **Additional Data Sources:** Integrating streaming counts or other song-level statistics could provide deeper insights into performance.
- **Improved Artist Information:** Additional details such as artist popularity, genres, and country of origin could improve artist-level analysis.
- **More Advanced Analysis:** Further analysis could explore relationships between popularity, chart position, release date, and other song characteristics.
- **Data Quality:** Additional cleaning and standardisation could improve consistency, especially for artist names, song names, and release information.
- **Performance Optimisation:** As the dataset grows, optimising the data model and measures could help maintain dashboard responsiveness.

## 10. Conclusion

This Power BI project transforms Spotify Top 50 Worldwide chart data into an interactive dashboard for exploring songs, artists, popularity, and chart performance.

By combining DAX measures, interactive slicers, multiple visualizations, and separate analytical pages, the dashboard makes it easier to understand the dataset from both an overall and individual-song or artist perspective.

The project also demonstrates the use of Power BI for data modelling, data analysis, visualization, and the development of interactive business intelligence reports.
