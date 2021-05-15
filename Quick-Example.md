## Create an EDQL request and run this script


Below is an example to quick create a edql request to query from Elasticsearch:

1.Create a edql file: **test.edql**

![](https://plugins.jetbrains.com/files/16364/737-page/7b8a1204-a671-4e6d-b76d-be02f894aea1)

2.Query all data from **myindex**:

```
#my elasticsearch host
HOST http://localhost:9200
#my basicauthorization, if no authorization skip it
Authorization "Basic xxx"

POST myindex/_search
{
  "query": {
    "match_all": {}
  }
}
```

3.Run this script file or run current POST request

![aaa](https://plugins.jetbrains.com/files/16364/737-page/ca5a6cdc-2416-43df-91bb-379683827a7a)

4.View the query result in the run window
![bb](https://plugins.jetbrains.com/files/16364/737-page/3213220c-567a-4da1-b81f-3f0aa19985fb)

5.Toggle table result to json

![ccc](https://plugins.jetbrains.com/files/16364/737-page/3ba8b7e5-e27d-4727-8bac-04ec773d8f06)