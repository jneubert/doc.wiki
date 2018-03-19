# Documentation

## Header

```sparql
# Purpose of the query,
# perhaps spanning multiple lines
#
# Additional comments (optional)
#
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
#
select ...
```

## Result variables

```sparql
select
  ?var1   # definition of ?var1
  ?var2   # definition of ?var2
where
```

# Statistics

## Count items separately, if above threshold

```sparql
select (count(?x) as ?countAll) (sum(?topX) as ?countTop)
where {
  # some pattern, e.g. from a ranking
  ?x :rank ?rank .
  bind((?rank <= 100), 1, 0) as ?topX)
}
``` 

## Percentage

with one decimal place

```sparql
select (concat(str(round((?part/?total)*1000)/10), ' %') as ?percentage)
```


### Casting

Enables pretty-printing stringified values while sorting by the integer value.

```sparql
select (count(?x) as ?countAll) (sum(?topX) as ?countTop)
select ?xyz (str(count(?xyz)) as ?prettyCount)
where {
  # ...
}
group by ?xyz
sort by desc(xsd:integer(?prettyCount))
```


# Federated queries (SERVICE clause)

Always use a `select` clause and possibly grouping/filtering/limits to restrict
to the minimum of rows required.


# Naming convention for cached result files

In directory `results` below the directory containing the query file. Version
information relevant for the result can be referenced in the file name:

    {query_name}.{main_dataset}_{version}[{additional_dataset}_{version}].json

* `main_dataset` should be identical to the endpoint used
* `additional_dataset` may refer to datasets referenced in service clauses or named graphs

