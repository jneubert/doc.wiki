
## Statistics - count separately, if above threshold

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
