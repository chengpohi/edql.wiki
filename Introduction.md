EDQL: Elasticsearch Data Query Language, it's fully compatible Kibana Dev Tools query syntax, can run on intellij directly and visualize data result as table mode, since JSON is noise, and it's hard to view directly. 

also exploring a better way to plot aggs result, for now it's supporting plotting date histogram, more chart type is coming. 

We can always find examples on: https://github.com/chengpohi/edql or https://plugins.jetbrains.com/plugin/16364-edql-elasticsearch-data-query-language

Features:
1. **plot aggs** result: line chart, exploring support more chart type !!!
2. **script language** query from Elasticsearch
3. **variables bind**, and ide jump support(go to declaration, find usages), variable types: string, boolean, number and json object4. 
4. **HOST bind**
5. keyword **autocomplete**
6. code format enabled
7. data result **visualization**
8. **runnable** support(run current request or run whole requests(when cursor on HOST))
9. **highlight** keyword
10. **live templates**: tq, ag, avg etc
11. **transfer/convert JSON request to Java request code**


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
      
more example can find on: https://github.com/chengpohi/edql