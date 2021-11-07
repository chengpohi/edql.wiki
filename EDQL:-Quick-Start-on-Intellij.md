## Quick start with EDQL Intellj Plugin

**EDQL** is same with normal Programming Language, like shell scripts, rest apis, EDQL script file suffix with **.edql**, example: **query.edql**, after installed the EDQL Intellij plugin, the Intellij can auto recognize the edql script file for supporting: Run, Highlight, Autocomplete, format, fold&unfold...


1. Create a edql file by **Intellij New File**: **query.edql**

![](https://plugins.jetbrains.com/files/16364/749-page/f5e98cdf-3850-4ac6-9ecc-75242bf443df)

2. Configure Host
**Host for Elasticsearch cluster**, the rest api http endpoint and port, **should point to the master host**, if not there will query the old data from slave host, since master still not sync data to slave

```
HOST http://localhost:9200

#OR

HOST https://xxxx.elastic-cloud.com:9243
```

3. Configure Authorization
If Elasticsearch cluster has configured the authorization(like elastic cloud, bonsaisearch etc), should set the authorization for connecting to Elasticsearch cluster, we configure authorization by 3 ways: Authorization header, Username and Password, ApiSecretId and ApiSecretSecret.

```
Authorization "Bear abc"

#OR

Username "elastic"
Password "password"

#OR

ApiSecretId ""
ApiKeySecret ""
```

4. Action for Index
When query to Elasticsearch Cluster, need to define the action with index, example: GET, POST, DELETE, PUT, so if want to query myindex:

```
POST my-index/_search

#OR

GET my-index/_mapping

#OR

GET _cluster/stats
```

5. Query DSL block
Query DSL block is same as the offcial Query DSL block: [Query DSL](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl.html)

```
POST my-index/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "term": {
            "title.keyword": "DGS10"
          }
        }
      ]
    }
  },
}
```

6. Run this Action
After we finish our Query DSL block, we can execute this Query DSL block by click Run or use Intellij Shortcut.

![Run Query DSL](https://plugins.jetbrains.com/files/16364/749-page/91f58cfe-c100-4c17-aee3-24b639552a8b)

7. View Result
After run, we can view the query result in the run result, for query source data, it's default has the table view to display the query result.

![Table Result](https://plugins.jetbrains.com/files/16364/749-page/7fb5e888-d1f0-4586-ba75-f92e2d630126)


# Full Script:

```
HOST http://localhost:9200
Authorization "Basic xxx"

POST myindex/_search
{
  "query": {
    "bool": {
      "must": [
      ]
    }
  }
}
```