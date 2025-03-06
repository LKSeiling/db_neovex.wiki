The notebook [`queryDB_examples.ipynb`](https://github.com/LKSeiling/db_neovex/blob/main/queryDB_examples.ipynb) holds various examples on how to use the database API.

Run it to see the results for yourself!

# EXAMPLE 1 : basic query
This example shows the **basic usage of the API** by getting get all alternative and legacy news posts for August.

You have two options using the [NEOVEXQueryWrapper](https://github.com/LKSeiling/db_neovex/wiki/API-Documentation#user-content-neovexquerywrapper):

## OPTION 1: specify all relevant information as part of the get_query_wrapper() function 

```
NEOVEXwrapper11 = get_query_wrapper(platform=['alt_news', 'legacy_news'], daterange=('2020-08-01','2020-08-31'))
NEOVEXwrapper11.execute_query()
```

## OPTION 2: specify all relevant information using 'set_' methods 

```
NEOVEXwrapper12 = get_query_wrapper()
NEOVEXwrapper12.set_platform(['alt_news', 'legacy_news'])
NEOVEXwrapper12.set_daterange('2020-08-01','2020-08-31')
NEOVEXwrapper12.execute_query()
```

**Note:** Both options are basically equivalent but the remainder of the examples uses the `set_` methods since they are a bit clearer.

# EXAMPLE 2: Aggregate queries
The API also allows you to run aggregate queries by summing over attributes. You can sum over...
## single attributes
```
NEOVEXwrapper2 = get_query_wrapper()
NEOVEXwrapper2.sum_rows(group_by="platform")
```

or
## a combination of attributes
```
NEOVEXwrapper2.sum_rows(group_by=["platform","date"])
```
