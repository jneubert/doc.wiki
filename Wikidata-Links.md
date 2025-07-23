Some links for working with Wikidata, mostly in the context of authority and KOS mappings.

See also [Wikidata Workflows](Wikidata-Workflows)

# Tools

## Browsing
- [Property Explorer](https://prop-explorer.toolforge.org/)
- [SQID](https://sqid.toolforge.org/#/) nice display, extremely useful for properties and classes
  - Display language depends on browser preference; switch by adding `&lang=en` (etc.) to the URL
- [List of KOS concordances](http://coli-conc.gbv.de/concordances/wikidata/) (coli-conc project, selection based on [BARTOC](https://bartoc.org/))
- [Wikidata as hub](https://hub.toolforge.org/)

## Querying
- SPARQL see [below](#sparql-queries)
- [Wikimedia REST API](https://wikimedia.org/api/rest_v1/)
- [Wikimedia URL Shortener](https://meta.wikimedia.org/wiki/Special:UrlShortener) ([help](https://meta.wikimedia.org/wiki/Wikimedia_URL_Shortener))

## Lookup, Visualization

- [Lookup by external identifier](https://wikidata-todo.toolforge.org/resolver.php)
  - https://wikidata-todo.toolforge.org/resolver.php?quick=VIAF:12307054
  - https://wikidata-todo.toolforge.org/resolver.php?prop=P227&value=120434059 
  - add "&project=sqid" for alternate display
- [Wikidata Graph Builder](https://angryloki.github.io/wikidata-graph-builder/?property=P279&item=Q17152639&mode=both)
- [Wikidata Edits Heatmap](https://wdrecentchanges.toolforge.org/)

## (Batch) editing, reconciliation
- [Mix'n'match](https://mix-n-match.toolforge.org/) ([User manual](https://meta.wikimedia.org/wiki/Mix%27n%27match/Manual)), [WD Magnus Manske talk](https://www.wikidata.org/wiki/User_talk:Magnus_Manske)
- [QuickStatements2](https://quickstatements.toolforge.org/) ([Help](https://www.wikidata.org/wiki/Help:QuickStatements))
- [OpenRefine](https://www.wikidata.org/wiki/Wikidata:Tools/OpenRefine)
  - [Demo at WikidataCon 2017](https://www.youtube.com/watch?v=kIpPZyZp1kI)
  - [Further links](https://openrefine-wikidata.toolforge.org/)
- [Google sheets Wikidata integration](https://meta.wikimedia.org/wiki/Wikipedia_Tools_for_Google_Spreadsheets)
  - [Blog](https://blogs.bodleian.ox.ac.uk/digital/2017/10/12/reconciling-database-identifiers-with-wikidata/) (incl. other tools), [Blog](https://blogs.bodleian.ox.ac.uk/digital/2018/02/12/a-reconciliation-recipe-for-wikidata/)


## List generation
- [PetScan](https://petscan.wmflabs.org/) ([User manual](https://meta.wikimedia.org/wiki/PetScan/en)) _not yet tested - seems to be quite powerful_
- [Beacon Generator](https://wikidata-todo.toolforge.org/beacon.php)

## Batch download of subsets
- [wdump - tool to create custom RDF dumps](https://wdumps.toolforge.org/)

## APIs

* [An introduction to using Wikidata APIs](https://agg-shashank.medium.com/an-introduction-to-using-wikidata-apis-a678ee6d2968)
* [SPARQL/SERVICE - mwapi](https://en.wikibooks.org/wiki/SPARQL/SERVICE_-_mwapi)
* [Wikibase/API](https://www.mediawiki.org/wiki/Wikibase/API)
* [Wikidata:REST API](https://www.wikidata.org/wiki/Wikidata:REST_API)
* [Wikibase REST API](https://doc.wikimedia.org/Wikibase/master/js/rest-api/) (formal definition)
* [freearhey / wikidata](https://github.com/freearhey/wikidata) (PHP search and retrieve)
* [Reconciliation API](https://openrefine.org/docs/technical-reference/reconciliation-api) (description)
* [Reconciliation service test bench](https://reconciliation-api.github.io/testbench/#/client/https%3A%2F%2Fwikidata.reconci.link%2Fen%2Fapi)
* [OpenRefine Wikibase - Wikibase reconciliation interface for OpenRefine](https://gitlab.com/nfdi4culture/ta1-data-enrichment/openrefine-wikibase)
* [Reconciliation Service API v0.2 - W3C](https://www.w3.org/community/reports/reconciliation/CG-FINAL-specs-0.2-20230410/)
* [tcdent / php-restclient](https://github.com/tcdent/php-restclient) (general PHP)

# SPARQL Queries

## Endpoints
- [Live SPARQL endpoint (WDQS)](http://query.wikidata.org)
  - [Help on WDQS result views specfics](https://www.wikidata.org/wiki/Wikidata:SPARQL_query_service/Wikidata_Query_Help/Result_Views)
- [Fuseki endpoint, with text search](http://zbw.eu/beta/sparql-lab/?endpoint=http://172.16.10.102:3030/wikidata/query&queryRef=https://api.github.com/repos/zbw/sparql-queries/contents/wikidata/search_person_by_gnd_names.rq) (loaded with Wikidata "truthy" RDF dump, as of 2017-07-12). _Only available within ZBW - sorry!_

## Query collections
- [ZBW queries on Wikidata (in SPARQL Lab)](https://github.com/zbw/sparql-queries/tree/master/wikidata)
- [ZBW queries on STW - Wikidata mapping (in SPARQL Lab)](https://github.com/zbw/sparql-queries/tree/master/stw#stw-mapping-to-wikidata)
- [Query examples](https://www.wikidata.org/wiki/Wikidata:SPARQL_query_service/queries/examples) (large colllection, by Wikidata)
- [Request a query](https://www.wikidata.org/wiki/Wikidata:Request_a_query)
- [Query optimization](https://www.wikidata.org/wiki/Wikidata:SPARQL_query_service/query_optimization)

## Selected example queries from WD

- [Interesting items near you](https://query.wikidata.org/#%23defaultView%3AMap%0ASELECT%20%3Fitem%20%3FitemLabel%20%3Fcoords%20%3FstatementCount%20WHERE%20%7B%0A%20%20BIND%28wd%3AQ6451%20AS%20%3Flocation%29.%20%23%20WMDE%20office%3B%20insert%20your%20location%20here%21%0A%20%20%3Flocation%20wdt%3AP625%20%3FlocationCoords.%0A%20%20SERVICE%20wikibase%3Aaround%20%7B%0A%20%20%20%20%3Fitem%20wdt%3AP625%20%3Fcoords.%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Acenter%20%3FlocationCoords%3B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20wikibase%3Aradius%2050.%0A%20%20%7D%0A%20%20MINUS%20%7B%20%3Fitem%20wdt%3AP31%2Fwdt%3AP279%2a%20wd%3AQ1496967.%20%7D%20%23%20territorial%20entities%20%28cities%2C%20%E2%80%A6%29%20are%20boring%0A%20%20%3Fitem%20%5Eschema%3Aabout%3F%2Fwikibase%3Astatements%20%3FstatementCount.%0A%20%20FILTER%28%3FstatementCount%20%3E%3D%2015%29.%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%20bd%3AserviceParam%20wikibase%3Alanguage%20%22en%22%2C%20%22de%22.%20%7D%0A%7D)
- [Map of "railway things" in Berlin, as classified by LinkedGeoData.org](https://query.wikidata.org/#%23defaultView%3AMap%0A%0APREFIX%20lgdo%3A%20%3Chttp%3A%2F%2Flinkedgeodata.org%2Fontology%2F%3E%0APREFIX%20geo%3A%20%3Chttp%3A%2F%2Fwww.opengis.net%2Font%2Fgeosparql%23%3E%0APREFIX%20geom%3A%20%3Chttp%3A%2F%2Fgeovocab.org%2Fgeometry%23%3E%0APREFIX%20bif%3A%20%3Cbif%3A%3E%0A%0ASELECT%20%3FrailwayThing%20%3Fgeometry%20%28SAMPLE%28%3Flabel%29%20AS%20%3Flabel%29%20%3Flayer%20WHERE%20%7B%0A%20%20SERVICE%20%3Chttp%3A%2F%2Flinkedgeodata.org%2Fsparql%3E%20%7B%0A%20%20%20%20%3FrailwayThing%20a%20lgdo%3ARailwayThing%3B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20geom%3Ageometry%20%5B%20geo%3AasWKT%20%3Fgeometry%20%5D.%0A%20%20%20%20FILTER%28bif%3Ast_intersects%28%3Fgeometry%2C%20bif%3Ast_point%2813.383333%2C%2052.516667%29%2C%200.1%29%29%0A%20%20%20%20OPTIONAL%20%7B%20%3FrailwayThing%20rdfs%3Alabel%20%3Flabel.%20%7D%0A%20%20%20%20OPTIONAL%20%7B%20%3FrailwayThing%20a%20lgdo%3ASubway.%20BIND%28%22subway%22%40en%20AS%20%3Fsubway%29%20%7D%0A%20%20%20%20OPTIONAL%20%7B%20%3FrailwayThing%20a%20lgdo%3ARail.%20BIND%28%22rail%22%40en%20AS%20%3Frail%29%20%7D%0A%20%20%20%20OPTIONAL%20%7B%20%3FrailwayThing%20a%20lgdo%3ALightRail.%20BIND%28%22light%20rail%22%40en%20AS%20%3Flightrail%29%20%7D%0A%20%20%20%20OPTIONAL%20%7B%20%3FrailwayThing%20a%20lgdo%3ATramway.%20BIND%28%22tramway%22%40en%20AS%20%3Ftramway%29%20%7D%0A%20%20%20%20OPTIONAL%20%7B%20%3FrailwayThing%20a%20lgdo%3APlatform.%20BIND%28%22platform%22%40en%20AS%20%3Fplatform%29%20%7D%0A%20%20%20%20OPTIONAL%20%7B%20%3FrailwayThing%20a%20lgdo%3AAbandonedRailway.%20BIND%28%22abandoned%20railway%22%40en%20AS%20%3Fabandoned%29%20%7D%0A%20%20%20%20OPTIONAL%20%7B%20%3FrailwayThing%20a%20lgdo%3AHistoricThing.%20BIND%28%22historic%22%40en%20AS%20%3Fhistoric%29%20%7D%0A%20%20%7D%0A%20%20BIND%28COALESCE%28%3Fsubway%2C%20%3Flightrail%2C%20%3Frail%2C%20%3Ftramway%2C%20%3Fplatform%2C%20%3Fabandoned%2C%20%3Fhistoric%2C%20%22other%22%40en%29%20AS%20%3Flayer%29%0A%7D%0AGROUP%20BY%20%3FrailwayThing%20%3Fgeometry%20%3Flayer)
- [Graph of operating systems](https://query.wikidata.org/#%23defaultView%3AGraph%0ASELECT%20DISTINCT%20%3Fos%20%3FosLabel%20%3FsubclassOf%20WHERE%20%7B%0A%20%20%3Fos%20wdt%3AP279%2a%20wd%3AQ9135%20.%0A%20%20OPTIONAL%20%7B%20%3Fos%20wdt%3AP279%20%3FsubclassOf%20%7D%20.%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%20bd%3AserviceParam%20wikibase%3Alanguage%20%22en%22%20%7D%0A%7D%0AORDER%20BY%20%3FosLabel)

## Documentation
- [WDQS user manual](https://www.mediawiki.org/wiki/Wikidata_query_service/User_Manual)
- [A guide to WDQS](https://www.wikidata.org/wiki/User:TweetsFactsAndQueries/A_Guide_To_WDQS)
- [RDF in Wikidata](https://www.wikidata.org/wiki/Wikidata:RDF)
  - [RDF dump format](https://www.mediawiki.org/wiki/Wikibase/Indexing/RDF_Dump_Format)
  - [Relation between properties in RDF and in Wikidata](https://www.wikidata.org/wiki/Wikidata:Relation_between_properties_in_RDF_and_in_Wikidata)
- [Wikibook SPARQL/WIKIDATA Qualifiers, References and Ranks](https://en.wikibooks.org/wiki/SPARQL/WIKIDATA_Qualifiers,_References_and_Ranks)
  - [RDF mapping diagram](https://en.wikibooks.org/wiki/SPARQL/WIKIDATA_Qualifiers,_References_and_Ranks#/media/File:Rdf_mapping-vector.svg)

# Statistics/analytics/downloads
- [Wikidata Statistics hub](https://www.wikidata.org/wiki/Wikidata:Statistics)
- [Wikidata Identifier Landscape](https://wmdeanalytics.wmflabs.org/WD_ExternalIdentifiersDashboard/)
- [Growth of items/properties/lexemes](https://grafana.wikimedia.org/dashboard/db/wikidata-datamodel?refresh=30m&panelId=3&fullscreen&orgId=1&from=now-2y&to=now)
- [Wikidata items/authors/edits](https://stats.wikimedia.org/wikispecial/EN/TablesWikipediaWIKIDATA.htm)
- [Wikimedia statistics](https://stats.wikimedia.org/) (esp. [Wikidata](https://stats.wikimedia.org/v2/#/wikidata.org))
- [Wikimedia analytics](https://analytics.wikimedia.org/)
- [Wikimedia downloads](https://dumps.wikimedia.org/)
- [Percentage of articles making use of data from Wikidata](https://wdcm.wmflabs.org/WD_percentUsageDashboard/)
- [Wikidata SPARQL Recent Changes](https://wikidata-todo.toolforge.org/sparql_rc.php)
- [WD edit stats](https://wikidata-todo.toolforge.org/wd_edit_stats.php)
- [WD Concepts Monitor](https://www.wikidata.org/wiki/Wikidata:Wikidata_Concepts_Monitor/WDCM_Journal)
- [Wikiscan](http://wikidata.wikiscan.org/) (global usage visualizations)
- [Quarry - Wikidata/Wikipedia statistics in SQL](https://quarry.wmflabs.org/) (w/o timeouts)
- [Wikidata QRank](https://github.com/brawer/wikidata-qrank)

# Guidelines

* Guidelines for [labels](https://www.wikidata.org/wiki/Help:Label) ([deutsch](https://www.wikidata.org/wiki/Help:Label/de)), [descriptions](https://www.wikidata.org/wiki/Help:Description) ([deutsch](https://www.wikidata.org/wiki/Help:Description/de))
* [further guidelines, general help](https://www.wikidata.org/wiki/Help:Contents)
* [delete item](https://www.wikidata.org/wiki/Wikidata:Requests_for_deletions)
* [How to use data on Wikimedia projects](https://www.wikidata.org/wiki/Wikidata:How_to_use_data_on_Wikimedia_projects)

# Wikidata projects

- [Wikidata Project Chat](https://www.wikidata.org/wiki/Wikidata:Project_chat)
- [WikiProject Authoritiy Control](https://www.wikidata.org/wiki/Wikidata:WikiProject_Authority_control)
- [WikiProject Economics](https://www.wikidata.org/wiki/Wikidata:WikiProject_Economics)
- [WikiProject Companies](https://www.wikidata.org/wiki/Wikidata:WikiProject_Companies)
- [Wikidata mailing list](https://lists.wikimedia.org/mailman/listinfo/wikidata)


# Literature

For my own publications re. Wikidata, see [User:Jneubert](https://www.wikidata.org/wiki/User:Jneubert)

- Jakob Voß et al.: [Normdaten in Wikidata](https://hshdb.github.io/normdaten-in-wikidata/) (2014)
- Denny Vrandecic, Markus Krötzsch: [Wikidata: a free collaborative knowledgebase](http://dl.acm.org/citation.cfm?id=2629489) (Comm. ACM, 2014)
- Joachim Neubert, Jakob Voß: [Wikidata as auhority linking hub](https://hackmd.io/p/S1YmXWC0e#/) (Presentation at ELAG, June 2017, Athens)
- Jakob Voß: [State of identifiers in Wikidata](https://zenodo.org/record/1037673) (Wikidatacon, Berlin 2017)
- Markus Krötzsch: [Ontological Modelling in Wikidata](https://iccl.inf.tu-dresden.de/w/images/e/ed/Ontology_modelling_Wikidata_Markus_Kroetzsch_WOP2018.pdf) (Workshop on Ontology Design and Patterns 2018 at ISWC 2018)

- Julia Beck, Beat Estermann, Birk Weiberg: [Ingesting Production Databases of the Performing Arts](https://www.wikidata.org/wiki/Wikidata:WikiProject_Performing_arts/Reports/Ingesting_Production_Databases_of_the_Performing_Arts), 30.06.2018


# Domain-specific applications working on Wikidata

- [Scholia](https://scholia.toolforge.org)
  - [An overview of Scholia](http://www2.imm.dtu.dk/pubdb/views/edoc_download.php/7003/pdf/imm7003.pdf)
  - [Bibliography of newspaper Articles by Kim Wall](https://scholia.toolforge.org/q-to-bibliography-templates?q=Q36519983) (in Danish Wikipedia)
- GeneWiki / WikiGenomes
  - http://wikigenomes.org/
  - https://academic.oup.com/database/article/doi/10.1093/database/bax025/3084697 
  - https://github.com/SuLab/wikidataintegrator
- [Wikidata as a knowledge graph for the life sciences](https://elifesciences.org/articles/52614) eLife 17-03-2020, A. Waagmeester et al. (incl. review process)
- [Yale Digital Preservation](https://guides.library.yale.edu/WikidataDigitalPreservation)
- [WikiProject Performing Arts](https://www.wikidata.org/wiki/Wikidata:WikiProject_Performing_arts)
- [Using Wikidata to build an authority list of Holocaust-era ghettos (EHRI)](https://blog.ehri-project.eu/2018/02/12/using-wikidata/)

