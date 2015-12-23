Downloaded gazetteer files from US Census (2015) from here: https://www.census.gov/geo/maps-data/data/gazetteer2015.html

## The county file has the following column headings:

1. USPS: two-letter state abbreviation
2. GEOID: INCITS 31 county code
3. ANSICODE: GNIS identifier
4. NAME: name of the county
5. ALAND: land area of county in square meters
6. AWATER: water area of county in square meters
7. ALAND_SQMI: land area of county in square miles
8. AWATER_SQMI: water area of county in square miles
9. INTPTLAT: interpolated latitude
10. INTPTLON: interpolated longitude

## Notes on process
1. need to import us-integral-geography.owl
2. need annotation properties:
   a. INCITS 31
   b. label
   c. editor preferred term
   d. GNIS identifier (need to create this one in us-basic-geography.owl)
3. need to filter out puerto rico and washington dc
4. need to create ontology IRI - http://us-<usps>-county-geography.owl
5. for each row in file:
   a. if usps != last usps, save current ontology file, create new one for new usps
   b. 