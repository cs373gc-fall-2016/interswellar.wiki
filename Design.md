# <a name="model"></a> Models
These are the models represented in the database:

**Stars**
* `id`: Integer, _primary key_
* `name`: String
* `mass`: Float (in Sun masses)
* `luminosity`: Float (logarithm in Sun brightness)
* `temperature`: Float (in Kelvin)
* `radius`: Float (in Sun radii)
* `constellation_id`: Integer, _foreign key_
* `publication_id`: Integer, _foreign key_

**Exoplanets**
* `id`: Integer, _primary key_
* `name`: String
* `mass`: Float (in Earth masses)
* `radius`: Float (in Earth radii)
* `orbital_period`: Float (in days)
* `year_discovered`: Integer
* `star_id`: Integer, _foreign key_
* `publication_id`: Integer, _foreign key_

**Constellation**
* `id`: Integer, _primary key_
* `name`: String
* `abbrev`: String
* `family`: String
* `meaning`: String
* `area`: Float (in square degrees)

**Publication**
* `id`: Integer, _primary key_
* `ref`: String
* `title`: String
* `year`: Integer
* `authors`: String
* `journal`: String
* `abstract`: String

# <a name="api"></a> API
**Stars Endpoint**  
The stars endpoint generates a list of all of the publications and information about the stars in JSON format. There are seven attributes that are returned from this endpoint. There are a total of five attributes that a star has. These attributes are: the name of the star, the mass of the star, the luminosity of the star, the temperature of the star, and the radius of the star. The remaining two fields are foreign keys to establish relationships to the constellation where a star belongs and the publication for where the star was discovered/published. There are two ways to get data for a star or stars. The first way allows for the application to get a list of all the stars in the database while the second way allows for the application to get only one instance of a star. For the latter instance, the star needs to be in the database in order for the retrieval to be successful.

**Constellations Endpoint**  
The constellations endpoint generates a list of all of the publications and information about the constellations in JSON format. There are a total of five attributes for each instance of a constellation object. The respective attributes are: the name of the constellation, the International Astronomical Union abbreviation of the constellation, the family of the constellation, the meaning of the constellation, and the area of the constellation. There is only one way to retrieve a constellation, and that one way will ultimately return a single constellation per retrieval.

**Publications Endpoint**  
The publications endpoint generates a list of all of the publications and information about the publications in JSON format. There are a total of five attributes for each instance of a publication object. The respective attributes are: the name of the publication, the year the publication was printed, authors of the publication, the journal that released the publication, and the abstract of the publication. There is only one way to retrieve a publication and that one way will return a single publication. 

**Exoplanet Endpoint**  
The exoplanets endpoint generates a list of all of the exoplanets and information about the exoplanets in JSON format. There are a total of five attributes for each exoplanet object. The five respective attributes are the following: the name of the exoplanet, the mass of the exoplanet, the radius of the exoplanet, the orbital period of the exoplanet, and the year that the exoplanet was discovered. The remaining fields are again foreign keys that establish relationships. A star_id shows us which star the exoplanet orbits and the publication_id shows us the paper that discovers our current exoplanet. There are two ways to retrieve an exoplanet or exoplanets. The first way is to retrieve a list of exoplanets and from that list each exoplanet object can be obtained. The second way is to retrieve a single exoplanet by attempting to reference an exoplanet by its primary key.

The link to the full API documentation is [here](http://docs.interswellarapi.apiary.io/#).

![](http://yuml.me/98b24dc6)

# <a name="search"></a> Search Capabilities

The search api allows for multi-word search over all models. Searching for a string will match case insensitively using the SQL ILIKE over all text fields. Searching for number will only search for exact matches. The API also supports two query combination modes for multi-word queries: AND and OR. In AND mode, only results that are present in the results for all words are listed; in OR mode, results that are present in any results are listed.