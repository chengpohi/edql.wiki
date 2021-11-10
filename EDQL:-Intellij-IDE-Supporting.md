# 1. Run
**EDQL** script support run request action directly on **Intellij** by click right **Run** icon or use the **Run shortcut**.

## 1.1 Run Single Request
We can run single request by click the request right icon directly or when cursor stay on the request action block use the Run shortcut directly. it will only run current request action and return current request action response.

## 1.2 Run Multiple Requests
If EDQL script has multiple request actions, we can run all request actions when cursor not stay on any request action block and use Run shortcut to run whole requests. For multiple request actions, multiple responses will return.

# 2. Live Templates
**EDQL** plugin already defined the common used Live Templates for intelligence, easily and quickly to write the request action or query conditions, so when input the below keyword, the Live Template will automatically expand.

Defined Live Templates:

1. search
```
POST /_search
{
}
```

* term
* clusterHealth
* clusterStats
* catIndices
* catHealth
* catNodes
* aggs
* term
* terms
* bool
* avg
* count
* from
* size
* qbm
* script
* range
* wildcard
* regexp
* profile
* explain
* mapping
* from
* field
* sort
* exists

# 3. Highlight
# 4. Autocomplete
# 5. Refactor
# 6. Format