# Climate comfort ranking of big cities, 2015–2024

How often the weather is comfortable in 473 big cities, by month and for the whole year. Each value is the share of daylight hours in 2015–2024 rated Great (85 or more out of 100) on a past-weather version of the [CurrentWeather comfort score](https://currentweather.org/comfort), calculated from hourly ERA5 data.

The same numbers are shown, with filters by month and country, at [currentweather.org/comfort-ranking](https://currentweather.org/comfort-ranking).

## File

`climate-comfort-ranking.csv`, UTF-8, one row per city, sorted by `whole_year`.

| Column | Meaning |
| --- | --- |
| `city` | City name (GeoNames); a few names occur twice in one country, the `page` column tells them apart |
| `country`, `country_code` | Country name and ISO 3166-1 alpha-2 code |
| `page` | The city's page on currentweather.org |
| `jan` … `dec` | Share of daylight hours rated Great in that month, %, rounded to a whole number |
| `whole_year` | Share of all daylight hours of the year rated Great, % |
| `best_month`, `worst_month` | Months with the highest and lowest share; on a tie, the earlier month |

## Method

- Each daylight hour gets a score from 0 to 100 from ERA5 2 m temperature, 2 m dew point, 10 m wind and precipitation. Daylight is between sunrise and sunset from the NOAA solar equations.
- Great is 85 or more: it feels like 9 to 26 °C and it does not rain. One small minus is allowed, slightly sticky air (dew point 13 to 18 °C, 55 to 65 °F) or a strong breeze (Beaufort force 6), but not both. Where the dew point is 18 °C (65 °F) or higher almost all the time, as in many hot, humid cities, no hour reaches Great.
- Feels-like uses the US National Weather Service wind chill and heat index. Rain strength uses the American Meteorological Society limits of 2.5 and 7.6 mm an hour.
- An hour counts as rainy from 0.5 mm. ERA5 gives the average rain of a square of about 28 km and shows light rain more often than a rain gauge in the city does, so smaller amounts are not counted.
- The full scoring rules are at [currentweather.org/comfort](https://currentweather.org/comfort).

## Limits

- Clouds, fog, smog, thunder and UV are not counted: a mild, dry hour counts as Great even when it is grey or hazy.
- ERA5 covers squares of about 28 km, so coasts, hills and local winds are smoothed out. In a check against weather stations in 9 cities, ERA5 daily highs were mostly 0.5 to 2.6 °C lower.
- In 52 cities the whole-year share was compared with ten years of airport weather reports (Iowa Environmental Mesonet). It was within 5 points in 41 of them and within 9 in 49, so cities a few points apart could change places. The largest gaps are high in the Andes, where ERA5 shows too much rain: Quito has 68% here and 94% at its airport, La Paz 46% and 64%.
- 17 cities whose ERA5 square lies more than 300 m higher or lower than the city, or more than 30 km away, are left out. Cities that share a square are listed once, under the capital if one of them is a national capital (Manila, not Caloocan), otherwise under the biggest.
- Cities are places with 1 million people or more in GeoNames; for some the count covers the wider municipality or metro area. Parts of a bigger city (for example Queens in New York) and towns counted with their whole district are left out.

## Sources and licence

- ERA5 hourly data on single levels, [time series](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-single-levels-timeseries), Copernicus Climate Change Service (C3S). Hersbach, H. et al. (2020), The ERA5 global reanalysis, Quarterly Journal of the Royal Meteorological Society 146, 1999–2049, doi:10.1002/qj.3803.
- City names, coordinates and population: [GeoNames](https://www.geonames.org/), CC BY 4.0.

## Changes

- 2026-12-31: an hour now counts as rainy from 0.5 mm; before, the limit was 0.1 mm. ERA5 shows light rain too often, and cities with frequent light rain came out too low (Bogotá 63% instead of 83%, Nairobi 69% instead of 84%). The whole-year share went up by 3 points on average, and no value went down. The list of cities did not change.
- 2026-12-19: 19 places left out that are parts of a bigger city or towns whose GeoNames population is that of a whole district (Queens, Sadr City, Soweto, Baoshan, Qingpu and Fengxiang (districts of Shanghai), Najafgarh, Rasapudipalem, Puyang in Zhejiang, Amua Ichemidiara, Budta, Bannu, Kakamega, Kallakurichi, Nowrangapur, Jepara, Yishui, Tirunelveli, Rangpur); Visakhapatnam added in place of Rasapudipalem, and Manila in place of Caloocan, which shares its ERA5 square. 491 cities became 473. Values of the other cities did not change.

Contains modified Copernicus Climate Change Service information 2026. Neither the European Commission nor ECMWF is responsible for any use that may be made of the Copernicus information or data it contains.

This dataset is published under [CC BY 4.0](LICENSE). Please credit it as:

> CurrentWeather, Climate comfort ranking of big cities, 2015–2024, https://currentweather.org/comfort-ranking

Also published with a DOI on Zenodo, [10.5281/zenodo.24889941](https://doi.org/10.5281/zenodo.24889941), and mirrored on [Kaggle](https://www.kaggle.com/datasets/currentweatherorg/climate-comfort-ranking-of-big-cities-2015-2024) and [Hugging Face](https://huggingface.co/datasets/currentweather/climate-comfort-ranking).

Questions: support@currentweather.org
