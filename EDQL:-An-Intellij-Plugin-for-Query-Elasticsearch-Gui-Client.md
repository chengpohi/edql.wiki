[EDQL](https://plugins.jetbrains.com/plugin/16364-elasticsearch-query--edql/): Intellij Plugin for Query Elasticsearch, it's fully compatible with Elasticsearch Query DSL syntax.
It's powerful for management ES documents and visualize views. such as: query result, aggregation result, export result, plot etc.
Since it works as script language, you can build your own query templates with function, variable, library by using productivity Intellij IDE.
Core Features:
1. Query Elasticsearch with Query DSL
2. Manage query result, including: add, delete, update document
3. Visualize query result as compact table and table functions
4. Plot aggregation result: line chart
5. Download/Export query result by CSV, Raw JSON, Images
6. Elasticsearch Host bind and Authorization bind
7. Fully Intellij operations support: go to declaration, find usages, extract, autocomplete, highlight, live templates, folding/unfolding
8. Intellij Run Configurations: run single request or run multiple requests
9. Transfer/convert query DSL to Java request code
10. Shell script syntax: variable, function, iteration, collect, type
Example:(test.edql)

```
#elasticsearch host
HOST http://localhost:9200
Authorization "Basic xxx"
local myindex = "myindex"
#display fields
local fields = [
  "a",
  "b",
  "c"
]
POST $myindex/_search
{
  "_source": $fields,
  "query": {
    "match_all": {}
  }
}
```

![](https://plugins.jetbrains.com/files/16364/screenshot_e7610b74-207c-4ba5-b416-50106360252f)

Install Plugin by: https://plugins.jetbrains.com/plugin/16364-elasticsearch-query--edql/
