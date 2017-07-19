
# SPARQL Queries

## Endpoints
- [live SPARQL endpoint](http://query.wikidata.org)
- [Fuseki endpoint, with text search(http://) from Wikidata "truthy" RDF dump, as of 2017-07-12

## Query collections
- [ZBW query examples (in SPARQL Lab)](https://github.com/zbw/sparql-queries/tree/master/wikidata)
- [Query examples](https://www.wikidata.org/wiki/Wikidata:SPARQL_query_service/queries/examples)

## Documentation
- [WDQS user manual](https://www.mediawiki.org/wiki/Wikidata_query_service/User_Manual)
- [A guide to WDQS](https://www.wikidata.org/wiki/User:TweetsFactsAndQueries/A_Guide_To_WDQS)
- [RDF in Wikidata](https://www.wikidata.org/wiki/Wikidata:RDF)
-- [RDF dump format](https://www.mediawiki.org/wiki/Wikibase/Indexing/RDF_Dump_Format)
-- [Relation between properties in RDF and in Wikidata](https://www.wikidata.org/wiki/Wikidata:Relation_between_properties_in_RDF_and_in_Wikidata)

## Selected example queries from WD

- [Interesting items near you](https://query.wikidata.org/#%23defaultView%3AMap%0ASELECT%20%3Fitem%20%3FitemLabel%20%3Fcoords%20%3FstatementCount%20WHERE%20%7B%0A%20%20BIND%28wd%3AQ6451%20AS%20%3Flocation%29.%20%23%20WMDE%20office%3B%20insert%20your%20location%20here%21%0A%20%20%3Flocation%20wdt%3AP625%20%3FlocationCoords.%0A%20%20SERVICE%20wikibase%3Aaround%20%7B%0A%20%20%20%20%3Fitem%20wdt%3AP625%20%3Fcoords.%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Acenter%20%3FlocationCoords%3B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20wikibase%3Aradius%2050.%0A%20%20%7D%0A%20%20MINUS%20%7B%20%3Fitem%20wdt%3AP31%2Fwdt%3AP279%2a%20wd%3AQ1496967.%20%7D%20%23%20territorial%20entities%20%28cities%2C%20%E2%80%A6%29%20are%20boring%0A%20%20%3Fitem%20%5Eschema%3Aabout%3F%2Fwikibase%3Astatements%20%3FstatementCount.%0A%20%20FILTER%28%3FstatementCount%20%3E%3D%2015%29.%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%20bd%3AserviceParam%20wikibase%3Alanguage%20%22en%22%2C%20%22de%22.%20%7D%0A%7D)

# Tools

- [Mix'n'match](), [Mnm user manual]() (slightly outdated)
- [QuickStatements2]()
- Autolist

# Wikidata projects

- [Wikidata Project Chat](https://www.wikidata.org/wiki/Wikidata:Project_chat)
- [WikiProject Authoritiy Control](https://www.wikidata.org/wiki/Wikidata:WikiProject_Authority_control)
- [WikiProject Economics](https://www.wikidata.org/wiki/Wikidata:WikiProject_Economics)


# Literature

- Jakob
- ...


# Applications working on Wikidata

- [Scholia](https://tools.wmflabs.org/scholia)

