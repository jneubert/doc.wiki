SPARQL Patterns
---------------

## Percentage

with one decimal place

    select (concat(str(round((?part/?total)*1000)/10), ' %') as ?percentage)

