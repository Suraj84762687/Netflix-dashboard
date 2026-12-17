# Netflix Content Dashboard

An interactive Microsoft Power BI dashboard for exploring Netflix catalogue metadata. The accompanying report describes titles with release years from 1925 to 2021 and reports 8,803 titles.

> This is a descriptive analysis of catalogue records. It does not use Netflix viewing history, watch time, subscriber behaviour, or Netflix internal data.

## Dashboard features

- KPI cards for titles, genres, ratings, and contributing countries
- Genre counts, including Drama, Documentaries, Stand-Up Comedy, and Kids' TV
- A Movies-versus-TV-Shows comparison
- A content-rating breakdown, including TV-MA, TV-14, PG-13, and TV-Y
- A treemap of the top 10 countries represented
- A release-year trend chart, showing a rise in titles after 2015
- Slicers for exploring by year, country, or title type

## Findings described in the report

- The report states that the dataset contains about 8,803 titles.
- It describes more than 6,000 movies and roughly 2,600 TV shows.
- The United States is the most represented country; India, the United Kingdom, Japan, and Canada are also prominent.
- Drama, Documentaries, Stand-Up Comedy, and Kids' TV are among the frequently represented genres.
- The number of titles by release year rises sharply after 2015.

These are patterns in the dataset—not measures of audience popularity or viewing behaviour.

## Tools

- Microsoft Power BI — dashboard and report
- Power Query — data cleaning and transformation, as described in the report
- DAX — measures and aggregations, as described in the report

## Repository files

- `netflix dashboard ai053.pbix` — Power BI report file
- `netflix dashboard report Ai 053.pdf` — accompanying project report

## Open the dashboard

Download the `.pbix` file and open it with Microsoft Power BI Desktop. The PDF is a static written report and does not provide interactive filtering.

## Data and limitations

The report describes a publicly available CSV dataset but does not give its exact source URL or licence. Verify and add the precise source and attribution before redistributing the data or report. The dashboard uses a static dataset, not a live Netflix catalogue; its findings depend on the dataset’s coverage and cleaning.
