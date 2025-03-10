The notebook [`queryDB_examples.ipynb`](https://github.com/LKSeiling/db_neovex/blob/main/queryDB_examples.ipynb) holds various examples on how to use the database API.

Run it to see the results for yourself!

# 1. Basic queries
This example shows the **basic usage of the API** by getting get all alternative and legacy news posts for August.

You have two options using the [NEOVEXQueryWrapper](https://github.com/LKSeiling/db_neovex/wiki/API-Documentation#user-content-neovexquerywrapper):

## using the get_query_wrapper() function 

```
NEOVEXwrapper11 = get_query_wrapper(platform=['alt_news', 'legacy_news'], daterange=('2020-08-01','2020-08-31'))
NEOVEXwrapper11.execute_query()
```

## using 'set_' methods 

```
NEOVEXwrapper12 = get_query_wrapper()
NEOVEXwrapper12.set_platform(['alt_news', 'legacy_news'])
NEOVEXwrapper12.set_daterange('2020-08-01','2020-08-31')
NEOVEXwrapper12.execute_query()
```

**Note:** Both options are basically equivalent but the remainder of the examples uses the `set_` methods since they are a bit clearer.

# 2. Aggregate queries
The API also allows you to run **aggregate queries** by summing over 
## 2.1. single attribute

```
NEOVEXwrapper2 = get_query_wrapper()
NEOVEXwrapper2.sum_rows(group_by="platform")
```

or
## 2.2. multiple attributes

```
NEOVEXwrapper2.sum_rows(group_by=["platform","date"])
```

# 3. Specialised queries
You can refine your query by setting specific configurations before running your query.
## 3.1. Text Search
### 3.1.1. Full text search
You can limit your query to **all content** that included specific text, **irrespective of casing**.

```
NEOVEXwrapper311 = get_query_wrapper()
NEOVEXwrapper311.set_string_match(match_string="Lizard")
NEOVEXwrapper311.execute_query()
```

### 3.1.2. Specified text search
You can also specify **which text fields** should contain the given text ("text", "title", or "all"), and if you want the search to be **case-sensitive**. 

```
NEOVEXwrapper312 = get_query_wrapper()
NEOVEXwrapper312.set_string_match(match_string="Chaos")
NEOVEXwrapper312.set_search_text(search_text="title")
NEOVEXwrapper312.set_case_sensitivity(case_sensitivity=True)
NEOVEXwrapper312.execute_query()
```

## 3.2. Author search
Another option is to limit the search to **specified authors**.

```
NEOVEXwrapper32 = get_query_wrapper()
NEOVEXwrapper32.set_author(author="juanlee337")
NEOVEXwrapper32.execute_query()
```

## 3.3. Label Settings
Some data within the database has additionally been labelled with labels for [LIWC](https://www.liwc.app/) and Conspiracy Theories. The **labels be excluded or included** when configuring the query. 

### 3.3.1. Label inclusion

```
NEOVEXwrapper331 = get_query_wrapper()
NEOVEXwrapper331.set_label_inclusion(labels=["liwc"])
NEOVEXwrapper331.execute_query()
```

### 3.3.2. Label exclusion

```
NEOVEXwrapper332 = get_query_wrapper()
NEOVEXwrapper332.set_label_exclusion(labels=["consp"])
NEOVEXwrapper332.execute_query()
```

# 4. Return Settings 
Per default, the [NEOVEXQueryWrapper](https://github.com/LKSeiling/db_neovex/wiki/API-Documentation#user-content-neovexquerywrapper) only returns the data from the `content` table, as specified in the [Structure of the NEOVEX Database](https://github.com/LKSeiling/db_neovex/wiki/Structure-of-NEOVEX-Database). However, you can also **adapt the configuration to include all platform- and label-specific data** in the dataframe returned by the API.

## 4.1. Include platform-specific data

```
NEOVEXwrapper41 = get_query_wrapper()
NEOVEXwrapper41.set_platform(['alt_news', 'legacy_news'])
NEOVEXwrapper41.set_daterange('2020-08-01','2020-08-31')
NEOVEXwrapper41.set_merge_platform_data(True)
NEOVEXwrapper41.execute_query()
```

## 4.2. Include label-specific data

```
NEOVEXwrapper42 = get_query_wrapper()
NEOVEXwrapper42.set_label_inclusion(labels=["liwc"])
NEOVEXwrapper42.set_daterange('2020-08-01','2020-08-31')
NEOVEXwrapper42.set_merge_label_data(True)
NEOVEXwrapper42.execute_query()
```

# 5. SQL query
In case the API's configuration options do not meet the requirements for the query you want to run over the (NEOVEX Database)[https://github.com/LKSeiling/db_neovex/wiki/Structure-of-NEOVEX-Database], you can also **directly query the database by passing an SQL query** as a string to the API.

```
own_query1 = """SELECT 
    c.subplatform,
    c.platform,
    c.language,
    COUNT(*) FILTER (WHERE l.V1_bin = 'true') AS true_count,
    COUNT(*) FILTER (WHERE l.V1_bin = 'false') AS false_count,
    COUNT(*) AS total_count,
    COUNT(*) FILTER (WHERE l.V1_bin = 'true')::FLOAT / COUNT(*) AS true_share
FROM 
    content c
JOIN 
    labels_consp l ON c.label_consp = l.id
WHERE
    c.language = 'eng'
    AND (c.platform = 'alt_news' OR c.platform = 'legacy_news')
GROUP BY 
    c.language, 
    c.platform, 
    c.subplatform
ORDER BY 
    c.platform, 
    c.subplatform,
    c.language"""

NEOVEXwrapper5 = get_query_wrapper()
NEOVEXwrapper5.query_db(str_query=own_query1)
```