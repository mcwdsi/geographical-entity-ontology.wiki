There is one OWL file for each U.S. state that contains the geographical regions of its counties (we do not yet have files for the counties as geopolitical organizations, although they is coming), of the form us-fl-county-geography.owl for Florida.  The permanent URL to the county file is then http://purl.obolibrary.org/obo/geo/us-fl-county-geography.owl 

I generated this file using Java code I wrote that leverages the OWL API.  It processes the the U.S. Census file downloadable from the U.S. Census site.

The OWL file includes the following for each county:
1. An OWL individual for the county itself
1. An assertion that it's a proper continuant part of the region
1. OWL individuals for it's land area and water area (qualities)
1. OWL individuals for measurements of its land and water area in square miles
1. OWL individual for the spatial region occupied by the geographical region
1. OWL individual for an interior point in that region
1. OWL individuals for latitude and longitude measurements of that point