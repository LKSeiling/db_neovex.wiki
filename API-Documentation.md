_for more details of the functioning of the API, see the source code at [`src/query_neovex.py`](https://github.com/LKSeiling/db_neovex/blob/funct%2Bdoc/src/query_neovex.py)_

_for sample usage see the [`queryDB_examples.ipynb`](https://github.com/LKSeiling/db_neovex/blob/main/queryDB_examples.ipynb) notebook_

# Basic functions

## Function: `get_config_dict`
Read database config from config file and return information as python
dict-


### Parameters
- **`config_path`**: Filepath of the .env file, default is './.env'


### Return
- python dictionary with keys HOST, UNAME, PW, DB_NAME, and BASE_PATH


## Function: `get_query_wrapper`
Initialize the [NEOVEXQueryWrapper](#NEOVEXQueryWrapper) with provided criteria and return the
instance.


### Parameters
- **`label_inclusion`**: Labels to in the query ["liwc" or "consp"], default is None
- **`label_exclusion`**: Labels to exclude from the query ["liwc" or "consp"], default is None
- **`platform`**: Platform(s) to query ["alt_news", "legacy_news", "4chan", "reddit", "twitter"], default is None (meaning all)
- **`subplatform`**: Subplatform(s) to query, default is None (meaning all)
- **`search_text`**: Columns that should be searched for a string match ["all", "text", "title"], default is "all"
- **`string_match`**: Specific text to search, default is None (meaning all posts will be returned)
- **`case_sensitivity`**: Determines if the string match should be case sensitive, default is False (not case-sensitive).
- **`language`**: Languages to include in the query, default is None (meaning all)
- **`daterange`**: Tuple of two strings  in 'YYYY-MM-DD' format specifying the date range for the query, default is None
- **`author`**: Limit query to specific author, default is None
- **`merge_platform_data`**: Boolean indicating if platform-specifc data should be returned also, default is False
- **`merge_label_data`**: Boolean indicating if label-specifc data should be returned also, default is False

# NEOVEXQueryWrapper

## Function: `__init__`
Initialize the DatabaseWrapper with connection details.


### Parameters
- **`dbname`**: Name of the database.
- **`user`**: Database user.
- **`password`**: User's password.
- **`host`**: Host of the database, default is 'localhost'.
- **`port`**: Port of the database, default is '5432'.
- **`label_inclusion`**: Labels to include in the query (e.g., "liwc" or "consp"), default is None.
- **`label_exclusion`**: Labels to exclude from the query (e.g., "liwc" or "consp"), default is None.
- **`platform`**: Platform(s) to query (e.g., "alt_news", "legacy_news", "4chan", "reddit", "twitter"), default is None (meaning all).
- **`subplatform`**: Subplatform(s) to query, default is None (meaning all).
- **`search_text`**: Columns that should be searched for a string match (e.g., "all", "text", "title"), default is "all".
- **`string_match`**: Specific text to search, default is None (meaning all posts will be returned).
- **`case_sensitivity`**: Determines if the string match should be case sensitive, default is False (not case-sensitive).
- **`language`**: Languages to include in the query, default is None (meaning all).
- **`daterange`**: Tuple of two strings in 'YYYY-MM-DD' format specifying the date range for the query, default is None.
- **`author`**: Limit query to a specific author, default is None.
- **`merge_platform_data`**: Boolean indicating if platform-specific data should be returned, default is False.
- **`merge_label_data`**: Boolean indicating if label-specific data should be returned, default is False.


## Function: `set_label_inclusion`
Set labels for inclusion in the query. Currently only \"liwc\" or
\"consp\" are accepted.


### Parameters
- **`labels`**: List of labels to include


## Function: `set_label_exclusion`
Set labels for exclusion in the query. Currently only \"liwc\" or
\"consp\" are accepted.


### Parameters
- **`labels`**: List of labels to exclude


## Function: `set_platform`
Set the platform for the query. Currently only \"alt_news\" (alternative
news), \"legacy_news\", \"4chan\", \"reddit\", and \"twitter\". Per
default (\"None\") all platforms are included.


### Parameters
- **`platform`**: Platform name, default is "None"


## Function: `set_subplatform`
Set the subplatform for the query. Per default (\"None\") all
subplatforms are included.


### Parameters
- **`subplatform`**: Subplatform name


## Function: `set_search_text`
Set the search_text setting, which determines the columns which should
be searched for a string match. Currently only \"all\", \"text\" or
\"title\" are accepted.


### Parameters
- **`search_text`**: Search_text setting, default is "all"


## Function: `set_case_sensitivity`
Set the case_sensitivity setting, which determines if the string match
should be case sensitive. The default is False (not case-sensitive).


### Parameters
- **`case_sensitivity`**: Case_sensitivity setting


## Function: `set_string_match`
Set the string match for the query.


### Parameters
- **`match_string`**: String to match in the text field


## Function: `set_language`
Set the language for the query.


### Parameters
- **`language`**: Language code


## Function: `set_daterange`
Set the date range for the query.


### Parameters
- **`start_date`**: Start date in 'YYYY-MM-DD' format
- **`end_date`**: End date in 'YYYY-MM-DD' format


## Function: `set_author`
Set the author for the query.


### Parameters
- **`author`**: Author name


## Function: `set_merge_platform_data`
Set the merge_platform_data setting. If true it will include additional
platform data from the platform-specific tables.


### Parameters
- **`merge_bool`**: merge_platform_data setting, default is False


## Function: `set_merge_label_data`
Set the merge_label_data setting. If true it will include additional
label data from the label-specific tables.


### Parameters
- **`merge_bool`**: merge_label_data setting, default is False


## Function: `get_criteria`
Return currently specified criteria.


### Return
- SQL query criteria.


## Function: `query_db`
Execute a query and fetch all results.


### Parameters
- **`sql_query`**: Query constructed using the python sql package
- **`str_query`**: passed directly as string


### Return
- Dataframe of query results


## Function: `execute_query`
Execute the constructed query and fetch all results.


### Return
- Dataframe of query results
