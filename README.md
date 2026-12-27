<a className="gh-badge" href="https://datahub.io/core/geo-admin1-us"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

Alaska is bigger than Texas, California and Montana put together. Outlines of the 50 US states and Washington, DC, 51 shapes in all, drawn simply enough for a map of the whole country. From Natural Earth (public domain), as GeoJSON with each state's name and two-letter code.


## Data
The data comes from [Natural Earth][naturalearth], a community effort to make visually pleasing, well-crafted maps with cartography or GIS software at small scale.

This dataset covers the United States of America. admin1 are the biggest administrative area below the country : ie the states. See [documentation][doc] for more information.

The shape of the admin1 have five fields : 
* name : the common name for this admin1 subdivision
* id : Natural Earth ``adm1_code`` for the subdivision inside the country, for example `USA-3514` for Minnesota. It is Natural Earth's own code, not a FIPS code
* state_code : the well known two letter code for the state
* country : name of the country
* ISO3166-1-Alpha-3 : three letters iso code of the country

[naturalearth]: http://www.naturalearthdata.com/
[datapackage]: https://datapackage.org/
[doc]: https://www.naturalearthdata.com/downloads/110m-cultural-vectors/110m-admin-1-states-provinces/

## License

All data is licensed under the [Open Data Commons Public Domain Dedication and License][pddl]. 

Note that the original data from [Natural Earth][naturalearth] is public domain. While no credit is 
formally required a link back or credit to [Natural Earth][naturalearth], [Lexman][lexman] and the [Open Knowledge Foundation][okfn] is much appreciated.

All source code is licenced under the [MIT licence][mit].

[mit]: https://opensource.org/licenses/MIT
[naturalearth]: http://www.naturalearthdata.com/
[pddl]: http://opendatacommons.org/licenses/pddl/1.0/
[lexman]: http://github.com/lexman
[okfn]: http://okfn.org/
