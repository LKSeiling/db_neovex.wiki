## CONTENT
this table holds information shared by all entries in the database as well as the information to link it to the platform- or label-specific information included in the tables below

| VAR NAME        | TYPE        | REQUIRED | KEY | UNIQUE | INDEX | DESCRIPTION                                         |
|-----------------|-------------|----------|-----|--------|-------|-----------------------------------------------------|
| id              | BIGSERIAL   | Y        | Y   | Y      | N     | identifier for single piece of content              |
| date            | DATE        | Y        | N   | N      | Y     | data published                                      |
| timestamp       | TIMESTAMP   | N        | N   | N      | N     | utc timestamp (if available)                        |
| text            | TEXT        | Y        | N   | N      | N     | text of content                                     |
| text_prep       | TEXT        | N        | N   | N      | N     | preprocessed text                                   |
| title           | VARCHAR(255)| N        | N   | N      | N     | title of content                                    |
| platform        | VARCHAR(50) | Y        | N   | N      | Y     | platform/outlet class where content was published   |
| subplatform     | VARCHAR(50) | Y        | N   | N      | Y     | subplatform/specific outlet where content was published |
| language        | VARCHAR(5)  | Y        | N   | N      | Y     | language of content                                 |
| content_id      | BIGINT      | Y        | alt_news(id), legacy_news(id), 4chan(id), reddit(id), twitter(id) | N | N | id to link content to platform-specific information|
| label_liwc      | BIGINT      | N        | label_liwc(id) | Y | N     | associated LIWC labels                             |
| label_consp     | BIGINT      | N        | label_consp(id) | Y | N     | associated Conspiracy Theory Labels                 |

---

## ALT_NEWS
this table holds information specific to alternative media content within the database

| VAR NAME        | TYPE        | REQUIRED | KEY | UNIQUE | INDEX | DESCRIPTION                                         |
|-----------------|-------------|----------|-----|--------|-------|-----------------------------------------------------|
| id              | BIGSERIAL   | Y        | Y   | Y      | N     | id to link platform-specific information to content |
| url             | TEXT        | Y        | N   | Y      | N     | url of alternative news piece                       |
| author          | VARCHAR(255)| N        | N   | N      | N     | author of alternative news piece                    |

---

## LEGACY_NEWS
this table holds information specific to legacy media content within the database

| VAR NAME        | TYPE        | REQUIRED | KEY | UNIQUE | INDEX | DESCRIPTION                                         |
|-----------------|-------------|----------|-----|--------|-------|-----------------------------------------------------|
| id              | BIGSERIAL   | Y        | Y   | Y      | N     | id to link platform-specific information to content |
| meta            | TEXT        | N        | N   | N      | N     | meta information of website of legacy media news piece |
| terms           | TEXT        | N        | N   | N      | N     |                                                     |
| author          | VARCHAR(255)| N        | N   | N      | N     | author of legacy media news piece                   |
| url             | TEXT        | N        | N   | Y      | N     | url of legacy media news piece                       |
| section         | VARCHAR(255)| N        | N   | N      | N     |                                                     |
| article_id      | BIGINT      | Y        | N   | Y      | N     |                                                     |

---

## FOURCHAN
this table holds information specific to 4chan content within the database

| VAR NAME           | TYPE        | REQUIRED | KEY | UNIQUE | INDEX | DESCRIPTION                                      |
|--------------------|-------------|----------|-----|--------|-------|--------------------------------------------------|
| id                 | BIGSERIAL   | Y        | Y   | Y      | N     | id to link platform-specific information to content |
| media_link         | TEXT        | N        | N   | N      | N     | link to attached media (if available)           |
| author             | VARCHAR(255)| N        | N   | N      | N     | author of 4chan post                            |
| nreplies           | BIGINT      | N        | N   | N      | N     | number of replies to 4chan post                 |
| num                | BIGINT      | N        | N   | N      | N     |                                                  |
| doc_id             | BIGINT      | N        | N   | N      | N     |                                                  |
| op                 | DOUBLE(1,3) | N        | N   | N      | N     |                                                  |
| poster_country     | DOUBLE(1,3) | N        | N   | N      | N     |                                                  |
| referencing_comment| DOUBLE(1,3) | N        | N   | N      | N     |                                                  |
| searchterm         | TEXT        | N        | N   | N      | N     |                                                  |
| subnum             | BIGINT      | N        | N   | N      | N     |                                                  |
| thread_id          | BIGINT      | N        | N   | N      | N     | id of thread in which 4chan post was published  |
| comments           | TEXT        | N        | N   | N      | N     |                                                  |

---

## REDDIT
this table holds information specific to reddit content within the database

| VAR NAME        | TYPE        | REQUIRED | KEY | UNIQUE | INDEX | DESCRIPTION                                         |
|-----------------|-------------|----------|-----|--------|-------|-----------------------------------------------------|
| id              | BIGSERIAL   | Y        | Y   | Y      | N     | id to link platform-specific information to content (permalink for RS / id for RC) |
| author          | VARCHAR(225)| N        | N   | N      | N     | author of reddit post                               |
| post_id         | VARCHAR(225)| N        | N   | N      | N     | id (RC)                                             |
| link_id         | VARCHAR(225)| N        | N   | N      | N     | id of the overarching submission (RC) replied to (RC)    |
| parent_id       | VARCHAR(225)| N        | N   | N      | N     | id of the comment which the post               |
| searchterm      | TEXT        | N        | N   | N      | N     | searchterm used to find reddit post                 |
| selftext        | TEXT        | N        | N   | N      | N     | body of the submission (RS)                         |
| terms           | TEXT        | N        | N   | N      | N     | searchterm used to find reddit post (for all posts) |
| type            | VARCHAR(225)| N        | N   | N      | N     | type of reddit post (RC/RS)                         |
| url             | TEXT        | N        | N   | Y      | N     | url of reddit post (in the raw data permalink for RS / blank for RC) |

---

## TWITTER
this table holds information specific to tweets within the database

| VAR NAME        | TYPE        | REQUIRED | KEY | UNIQUE | INDEX | DESCRIPTION                                         |
|-----------------|-------------|----------|-----|--------|-------|-----------------------------------------------------|
| id              | BIGSERIAL   | Y        | Y   | Y      | N     | id to link platform-specific information to content |
| tweet_id        | BIGINT      | N        | N   | Y      | N     | id of tweet                                         |
| ref             | VARCHAR(225)| N        | N   | N      | N     | type of reference                                   |
| refid           | VARCHAR(225)| N        | N   | N      | N     | id of the post which the tweet refers to            |
| author_id       | BIGINT      | Y        | Y   | N      | N     | id of twitter account who published tweet           |
| sampled         | BOOL        | N        | N   | N      | N     | indicates whether the data comes exclusively from another dataset (full sample from the testweeks) used for a project, not completely a subset of the current data (in the folder "0_Full_Data_Classified”) |

---

## TWITTER_USER
this table holds all twitter users referenced in the twitter table

| VAR NAME        | TYPE        | REQUIRED | KEY | UNIQUE | INDEX | DESCRIPTION                                         |
|-----------------|-------------|----------|-----|--------|-------|-----------------------------------------------------|
| author_id       | BIGINT      | Y        | Y   | Y      | N     | id of twitter account                               |
| username        | VARCHAR(50) | N        | N   | N      | N     | username of twitter account                         |

---

## LABELS_CONSP
this table holds all conspiracy theory-related content labels assigned to content in the database

| VAR NAME        | TYPE        | REQUIRED | KEY | UNIQUE | INDEX | DESCRIPTION                                         |
|-----------------|-------------|----------|-----|--------|-------|-----------------------------------------------------|
| id              | BIGSERIAL   | Y        | Y   | Y      | N     | identifier for single piece of content              |
| V1_bin          | BOOL        | Y        | N   | N      | N     | binary classification of content as conspiracy theory related |
| V1_prob         | DOUBLE(1,3) | Y        | N   | N      | N     | probability of classification of content as conspiracy theory related |
| V2_GR_bin       | BOOL        | Y        | N   | N      | N     | binary classification of content as related to great replacement |
| V2_GR_prob      | DOUBLE(1,3) | Y        | N   | N      | N     | probability of classification of content as related to great replacement |
| V2_NWO_bin      | BOOL        | Y        | N   | N      | N     | binary classification of content as related to new world order |
| V2_NWO_prob     | DOUBLE(1,3) | Y        | N   | N      | N     | probability of classification of content as related to new world order |

---

## LABELS_LIWC
this table holds all LIWC-related content labels assigned to content in the database

for more information see [Boyd, R. L., Ashokkumar, A., Seraj, S., & Pennebaker, J. W. (2022). The development and psychometric properties of LIWC-22. Austin, TX: University of Texas at Austin](https://www.liwc.app/)

| VAR NAME        | TYPE        | REQUIRED | KEY | UNIQUE | INDEX | DESCRIPTION                                         |
|-----------------|-------------|----------|-----|--------|-------|-----------------------------------------------------|
| id              | BIGSERIAL   | Y        | Y   | Y      | N     | identifier for single piece of content              |
| BigWords        | DOUBLE(1,3) | Y        | N   | N      | N     | Percent words 7 letters or longer                   |
| Segment         | INT         | Y        | N   | N      | N     | value created by LIWC                               |
| WC              | INT         | Y        | N   | N      | N     | Total word count                                    |
| allnone         | DOUBLE(1,3) | Y        | N   | N      | N     | All-or-none                                          |
| cause           | DOUBLE(1,3) | Y        | N   | N      | N     | Causation                                           |
| certitude       | DOUBLE(1,3) | Y        | N   | N      | N     | Certitude                                           |
| cogproc         | DOUBLE(1,3) | Y        | N   | N      | N     | Cognitive processes                                 |
| differ          | DOUBLE(1,3) | Y        | N   | N      | N     | Differentiation                                     |
| discrep         | DOUBLE(1,3) | Y        | N   | N      | N     | Discrepancy                                         |
| emo_anger       | DOUBLE(1,3) | Y        | N   | N      | N     | Anger                                               |
| emo_anx         | DOUBLE(1,3) | Y        | N   | N      | N     | Anxiety                                             |
| emo_neg         | DOUBLE(1,3) | Y        | N   | N      | N     | Negative emotion                                    |
| emo_pos         | DOUBLE(1,3) | Y        | N   | N      | N     | Positive emotion                                    |
| emo_sad         | DOUBLE(1,3) | Y        | N   | N      | N     | Sad                                                 |
| emotion         | DOUBLE(1,3) | Y        | N   | N      | N     | emotion                                             |
| insight         | DOUBLE(1,3) | Y        | N   | N      | N     | insight                                             |
| prep            | DOUBLE(1,3) | Y        | N   | N      | N     | Prepositions                                        |
| tentat          | DOUBLE(1,3) | Y        | N   | N      | N     | Tentative                                           |
