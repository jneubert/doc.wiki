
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
