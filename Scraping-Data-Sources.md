# Data Sources and Scripts
The data in interswellar's was scraped from a variety of data sources, including:
* [NASA Exoplanet Archive](http://exoplanetarchive.ipac.caltech.edu/)
* [SIMBAD Astronomical Database](http://simbad.u-strasbg.fr/simbad/)
* [Astrophysics Data System](https://ui.adsabs.harvard.edu/)
* [Astropy](http://www.astropy.org/)
* [Wikipedia](https://en.wikipedia.org/w/api.php)

The data sources were scraped using six Python scripts:
* nasa_stars.py
* nasa_planets.py
* pub_for_star.py
* fill_pub.py
* constel_data.py
* star_constel.py

# Tools
The primary library used to scrape data is [requests](http://docs.python-requests.org/en/master/). Requests is a python library that makes HTTP requests extremely simple. To make a get request and retreive a JSON output, the code is as simple as

```
resp = requests.get(url)
resp.raise_for_status()
return resp.json()
```

Other tools and libraries include [re](https://docs.python.org/3.4/library/re.html) and [astropy](http://www.astropy.org/)

# Data loss, Idempotence, and Logging
As it turns out, the sheer amount of data available to be scraped is massive, inconsistently formatted, and error prone. With more than 4000 stars and 3000 exoplanets, we had to deal with issues such as run-time, fault tolerance, and graceful degradation.

Because the scraping scripts can take several hours to complete, running into an error in the middle of the script and losing all the data results in high iteration time and hinders rapid prototyping. Therefore, a script crashing is unacceptable and should be avoided at all costs. The proper way to deal with errors is to log the error, degrade gracefully, and retry later. To make sure the scrapers always interface with the database in a safe way, we created a small library that provides a level of abstraction to all scrapers.

The most important functions in the scraper library are the create_or_update functions. These exhibit the property of idempotence. Formally, a function _f_ is idempotent if repeatedly calling _f_ always results in the same global state. The create_or_update functions first checks to see if a given object is in the database. If it is not, it creates the object and adds it to the db session; if it is, it updates the object in the database. This means that the end result of the first invocation of create_or_update on an object is exactly the same as all additional invocations of the same function with the same parameters. This is what guarantees safety; even if a create_or_update fails, we can easily rerun the call with no danger to data integrity.

Another useful feature we added to our scraping library is frequent logging. Every time an object is created, updated, or deleted, the library generates a log line with the details of the object's new state. Every time an error occurs, a warning log line is generated indicating the operation that failed, and on which object it failed on. This allows us to easily see the aggregate results of our scripts and retry failed operations accordingly.

Finally, the scraping library provides a place to catch any exceptions thrown by the client script to ensure the program does not crash, avoiding the data loss incurred by such a crash.

# Script details
## nasa_stars.py
This script reads data from the mission_stars table from the NASA Exoplanet Archive. It reads the basic properties of the stars, including names, masses, temperatures, luminosities, and radii.

## nasa_planets.py
This script reads data from the multiexopars table from the NASA Exoplanet Archive. It reads the basic properties of the exoplanets, and creates stars for them if they do not previously exist in the db. It also creates some blank publications to reference.

## pub_for_star.py
This script queries SIMBAD to get a list of publications referencing each star, creates a publication for the earliest publication for each star, and connects the star to the publication.

## fill_pub.py
This script queries ADS using the python [ads](https://pypi.python.org/pypi/ads/0.12.1) library. It pulls the standard data fields for publications from the data source and puts them in the database

## constel_data.py
This script queries wikipedia for the (88 modern constellations)[https://en.wikipedia.org/wiki/88_modern_constellations] and their associated data fields.

## star_constel.py
This script queries SIMBAD for the [ICRS Coordinates](https://en.wikipedia.org/wiki/International_Celestial_Reference_System) of each star, then uses astropy to compute the constellation name given those coordinates, and stores that constellation reference in the db
