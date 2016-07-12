Welcome to the geographical-entity-ontology (GEO) wiki!

# Rationale and description
<p><img src="https://upload.wikimedia.org/wikipedia/commons/9/97/The_Earth_seen_from_Apollo_17.jpg" align="right" width="300" height="300"/>
The term 'United States' refers to either (1) the sovereign nation state or (2) the geographical region claimed and governed by the nation state.  For example, when we say "The United States declared war on Germany in 1941", we are talking about (1).  However, when we say "The Colorado River is located in the United States", we are talking about (2).  Further, note that the United States has been the same nation since at least the U.S. Constitution was ratified in 1788.  However, its territory has progressively expanded since that time.  There do not exist new instances of the United States as a nation each time it adds territory.  Numerous nations undergo such changes while still being the same nation. Thus, equating a nation with its territory is a category mistake.</p>

Therefore, GEO will represent both geopolitical organizations and their subdivisions as well as the geographical regions over which they have jurisdiction.  For example, there will be a different IRI for Florida (the U.S. state) and its territory or geographical region (region of Florida).

The permanent URL (PURL) to the most recent release of GEO is http://purl.obolibrary.org/obo/geo.owl

The PURL to the development version of GEO is http://purl.obolibrary.org/obo/geo/dev/geo.owl

Note that geo.owl (both development and production versions) does not contain any individuals.  The individuals are now modularized into different OWL files, each with its own PURL.

The issue tracker for GEO is at https://github.com/ufbmi/geographical-entity-ontology/issues


# Update 2016-03-26
1. New modular architecture: individuals no longer in geo.owl.  Now modularized into multiple files:
  * basic-geography.owl
  * nation-geography.owl
  * nation-instances.owl
  * nation-and-dependency-instances.owl
  * nation-and-dependency-geography.owl
  * us-basic-geography.owl
  * us-integral-geography.owl
  * us-dependency-geography.owl
1. Added US county files, including land and water area measurements, and centroid longitude and latitude.


# Update 2016-07-11 - Classification of Taiwan
## Background
Since the defeat of the Republic of China (ROC) in 1949 at the hands of the Communist Party of China during the Chinese civil war, and its subsequent retreat to the Taipei, the question of whether or not Taiwan can be considered a sovereign state has always been a [contentious one](https://en.wikipedia.org/wiki/Political_status_of_Taiwan). As such, to simply classify Taiwan as a sovereign state in the same way that we classify the United States as sovereign would be factually incorrect. Due to the complex nature of the sovereignty of Taiwan, we have decided to enumerate our rationale for classifying and defining 'Taiwan' in the manner with which it is presented in GEO.
## Rationale
The definition of 'statehood' that is specified by the Montevideo Convention, and serves as the most widely-cited definition of the term, is as follows:
> The state as a person of international law should possess the following qualifications: (a) a permanent population; (b) a defined territory; (c) government; and (d) capacity to enter into relations with the other states.

Generally, any geopolitical entity that meets this definition is considered to be a *de facto* state.   

That being said, China argues that this is superseded by the authority of the UN, wherein only 21 states recognize Taiwan's independence, and in which Taiwan has been barred from membership. It also argues that, because [UN Assembly Resolution 2758](https://documents-dds-ny.un.org/doc/RESOLUTION/GEN/NR0/327/74/IMG/NR032774.pdf?OpenElement) states, 
>Recognizing that the representatives of the Government of the People's Republic of China are the only lawful representatives of China to the United Nations, the UN only recognizes the People's Republic of China as having sovereignty. 

However, this resolution makes no reference to the legal status of Taiwan's statehood, and was meant to clarify that only representatives from the People's Republic of China, and not Taiwan, represented China in the UN.

This barring of membership to the UN is mostly a doing of Chinese political maneuvering, in which Resolution 2758 is usually invoked when attempts are made to include Taiwan into the UN. Because it is not a member of the UN and because only a small minority of UN members recognize its sovereignty, Taiwan is not considered to be a *de jure* state (i.e., a state according to international law).

Hence, because Taiwan does meet the requirements of a *de facto* state, but is only recognized by a [handful of states](https://en.wikipedia.org/wiki/Foreign_relations_of_Taiwan) as being sovereign and has essentially been barred access from the United Nations, in addition to the World Health Organization, we have decided to classify it as a *de facto* state.