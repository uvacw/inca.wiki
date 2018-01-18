## Get all articles from multiple specified outlets in a given time range

- listofdoctypes is a list of doctypes
- fromdate and todate are strings of the form '2011-01-31'

```
query = {
    "query": {
     "bool": {
        "filter": [ {'bool': {'should': [{ "match": { "doctype.keyword": d}} for d in listofdoctypes]}},
      { "range": { "publication_date": { "gte": fromdate, "lt":todate }}}
           ]
      }
   }
}
```

## The same, but only if one of several phrases is occuring in the eadline:

```
from inca import Inca
myinca = Inca()

fromdate = '2015-01-01'
todate = '2018-01-02'
listofdoctypes = ['nu','nrc (www)','volkskrant (www)']

q = {"query": {
        "bool": {
           "must": [
              {"query_string" : {
              "fields" : ["title", "title_rss"],
              "query" : '"Europese Commissie" OR "Europese Centrale Bank"',
              "use_dis_max" : 'true'}}],
        "filter": [ {'bool': {'should': [{ "match": { "doctype.keyword": d}} for d in listofdoctypes]}},
      { "range": { "publication_date": { "gte": fromdate, "lt":todate }}}]}
        }}


g = myinca.database.document_generator(q)

first = next(g)
``` 