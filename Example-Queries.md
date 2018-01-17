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