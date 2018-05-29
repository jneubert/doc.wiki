see also [Wikidata Links](Wikidata-Links)

# Load Mix'n'match

## interactive
- SPARQL Lab query ([example](http://zbw.eu/beta/sparql-lab/?endpoint=http://zbw.eu/beta/sparql/stw/query&queryRef=https://api.github.com/repos/zbw/sparql-queries/contents/stw/stw_mix_n_match.rq)) 
- save result as CSV (YASR download button)
- open file and paste into http://www.becsv.com/csv-tsv.php, with options
  - *Result Control* 'First row is column names' deactivated
  - *Result Separator* 'Tab'
- *Convert CSV to Delimited*
- Copy&paste result into https://tools.wmflabs.org/mix-n-match/import.php

## command line
- execute local query file
```bash
  curl -d "query=`cat stw_mix_n_match.rq`&output=tsv" http://zbw.eu/beta/sparql/stw/query

  curl --silent \
      --data "query=`cat stw_w_en_mnm.rq`&output=tsv" \  # query file + output format
       http://zbw.eu/beta/sparql/stw/query \  # endpoint
     | tail -n +2 \  # skip first line with variable names 
     | sed 's/^"//' | sed 's/"$//' | sed 's/"\t"/\t/g' \  # remove enclosing quotes
     > stw_w_en_mnm.tsv  # output file
```
- upload in https://tools.wmflabs.org/mix-n-match/import.php

# Move, merge and split items

- [Help:Merge](https://www.wikidata.org/wiki/Help:Merge)
- [Help:Split an item](https://www.wikidata.org/wiki/Help:Split_an_item)
- Copy: like Split (yet error prone)

