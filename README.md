[Fotocasa](https://apify.com/ralvaromariano/fotocasa?fpr=data)

# Fotocasa Scraper

This Actor allows you to scrape **real estate listings** from **Fotocasa**. You can specify the **location** and the **number of pages** to scrape, and the scraped data will be pushed to your Apify dataset for further use.

## Features

- Search properties in Spain by specifying a location.
- Scrape multiple pages of listings from Fotocasa.
- Data is fetched and automatically pushed to an Apify dataset for further processing or analysis.

## Input Parameters

The Actor accepts the following input parameters:

| Parameter | Description | Type | Default |
| --- | --- | --- | --- |
| **Location** | The approximate location where you want to search for real estate. (e.g., "Madrid") | String | "Madrid" |
| **Pages** | The number of pages to scrape. | Integer | 1 |