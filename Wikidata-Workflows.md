see also [Wikidata Links](Wikidata-Links)

# Search item by external ID

- interactively in search box: `haswbstatement:P227=118578537`
- https://tools.wmflabs.org/wikidata-todo/resolver.php?quick=VIAF:12307054
- https://tools.wmflabs.org/wikidata-todo/resolver.php?prop=P227&value=120434059
- https://tools.wmflabs.org/hub/P227:118578537?site=wikidata

# Load Mix'n'match

Input created through a [YASR](http://yasr.yasgui.org) web frontend or directly by a Jena [Fuseki](https://jena.apache.org/documentation/serving_data/) SPARQL endpoint.

## interactive
- SPARQL Lab query ([example](http://zbw.eu/beta/sparql-lab/?endpoint=http://zbw.eu/beta/sparql/stw/query&queryRef=https://api.github.com/repos/zbw/sparql-queries/contents/stw/stw_mix_n_match.rq) - _query is directed at [STW thesaurus (SKOS)](http://zbw.eu/stw), but can be adapted and run against another endpoint._)
- Save result as CSV (YASR download button)
- Open file and paste into http://www.becsv.com/csv-tsv.php, with options
  - *Result Control* 'First row is column names' deactivated
  - *Result Separator* 'Tab'
- *Convert CSV to Delimited*
- Open [Mix'n'match](https://tools.wmflabs.org/mix-n-match/) and log into WiDaR
- Copy&paste result into https://tools.wmflabs.org/mix-n-match/import.php

## command line
- Execute local query file
```bash
  curl --silent \
      -H "Content-type: application/sparql-query" \
      -H "Accept: text/tab-separated-values; charset=utf-8" \
      --data-binary @stw_w_en_mnm.rq       \  # query file + output format
     http://zbw.eu/beta/sparql/stw/query   \  # endpoint
     | tail -n +2 \  # skip first line with variable names 
     | sed 's/^"//' | sed 's/"$//' | sed 's/"\t"/\t/g' \  # remove enclosing quotes
     > stw_w_en_mnm.tsv  # output file
```
- Open [Mix'n'match](https://tools.wmflabs.org/mix-n-match/) and log into WiDaR
- Upload in https://tools.wmflabs.org/mix-n-match/import.php

# Move, merge and split items

- [Help:Merge](https://www.wikidata.org/wiki/Help:Merge)
- [Help:Split an item](https://www.wikidata.org/wiki/Help:Split_an_item)
- Copy: like Split (yet error prone)
