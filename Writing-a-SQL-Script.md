**It might be useful to look at these [examples](https://github.com/amanabhishk/hadoop_guide/tree/master/examples) while going over this page.**

***


## Specifying Job Output

The first line in any SQL file is something like:

`insert overwrite directory 'hdfs://hadoop1.cs.wisc.edu:8020/user/aabhishek/this_file'`

This line determines what the output file will be named. In this example, it will be named `this_file`, and once the pull is finished you would be able to see it by doing:

`hadoop fs -ls`

When you write a new script, you should change the file name to something descriptive and avoid overwriting a file that exists already. If you wanted to delete the output from our example, you can do:

`hadoop fs -rm -r -skipTrash this_file`


## Selecting Fields from the Tables

The second thing in a SQL file is this:

`SELECT id_str, created_at, user.id_str, regexp_replace(user.name, '[\\s]+', " "), user.screen_name, regexp_replace(user.description, '[\\s]+', " "), user.followers_count, user.friends_count, user.verified, geo.type, geo.coordinates, regexp_replace(text, '[\\s]+', " "), retweeted_status.id_str, retweeted_status.created_at, retweeted_status.user.id_str, regexp_replace(retweeted_status.user.name, '[\\s]+', " "),retweeted_status.user.screen_name, regexp_replace(retweeted_status.user.description, '[\\s]+', " "), retweeted_status.user.followers_count, retweeted_status.user.friends_count, retweeted_status.user.verified, retweeted_status.geo.type, retweeted_status.geo.coordinates, regexp_replace(retweeted_status.text, '[\\s]+', " ")`

Which would be in a single line or multiple (like [this](https://github.com/amanabhishk/hadoop_guide/blob/master/examples/username.sql) or [this](https://github.com/amanabhishk/hadoop_guide/blob/master/examples/geotagged1.sql))  - it doesn't matter.

This line tells hadoop what fields we are interested in - and the fields specified above and in example files are in fact all the available fields in our dataset so you won't have to modify anything.

## Specifying the "table"

Data on hadoop exists in different "tables" (files). Which years' data is in which table could change (Alex maintains this so its up to her), but it changes rarely. To get information regarding this, you can do 

`hdfs dfs -ls /user/ahanna/gh*`

Today (July 8, 2018), doing so returns the following:


	Found 2 items
	-rw-r--r--   2 ahanna hadoop   1699758080 2014-02-16 18:44 /user/ahanna/gh/gh.20120208.json.gz
	-rw-r--r--   2 ahanna hadoop 149444872392 2014-03-21 20:45 /user/ahanna/gh/gh.20140320.json
	Found 5 items
	drwxr-xr-x   - ahanna hadoop            0 2016-07-18 23:49 /user/ahanna/gh_raw/year=2013
	drwxr-xr-x   - ahanna hadoop            0 2016-07-23 07:22 /user/ahanna/gh_raw/year=2014
	drwxr-xr-x   - ahanna hadoop            0 2016-12-02 01:22 /user/ahanna/gh_raw/year=2016
	drwxr-xr-x   - ahanna hadoop            0 2017-12-02 01:30 /user/ahanna/gh_raw/year=2017
	drwxr-xr-x   - ahanna hadoop            0 2018-03-02 01:35 /user/ahanna/gh_raw/year=2018
	Found 2 items
	drwxr-xr-x   - ahanna hadoop            0 2014-03-16 13:06 /user/ahanna/gh_rc/year=2012
	drwxr-xr-x   - ahanna hadoop            0 2014-04-17 13:40 /user/ahanna/gh_rc/year=2013
	Found 6 items
	drwxr-xr-x   - ahanna hadoop            0 2014-04-28 16:24 /user/ahanna/gh_rc2/year=2013
	drwxr-xr-x   - ahanna hadoop            0 2016-07-23 07:27 /user/ahanna/gh_rc2/year=2014
	drwxr-xr-x   - ahanna hadoop            0 2016-02-09 15:32 /user/ahanna/gh_rc2/year=2015
	drwxr-xr-x   - ahanna hadoop            0 2016-12-02 01:26 /user/ahanna/gh_rc2/year=2016
	drwxr-xr-x   - ahanna hadoop            0 2017-07-24 15:05 /user/ahanna/gh_rc2/year=2017
	drwxr-xr-x   - ahanna hadoop            0 2018-01-17 11:29 /user/ahanna/gh_rc2/year=2018
	Found 3 items
	drwxr-xr-x   - ahanna hadoop            0 2017-03-17 15:54 /user/ahanna/gh_rc3/year=2016
	drwxr-xr-x   - ahanna hadoop            0 2017-12-02 01:39 /user/ahanna/gh_rc3/year=2017
	drwxr-xr-x   - ahanna hadoop            0 2018-03-02 01:39 /user/ahanna/gh_rc3/year=2018
	Found 2 items
	drwxr-xr-x   - ahanna hadoop            0 2017-03-17 15:50 /user/ahanna/gh_rc3_raw/year=2016
	drwxr-xr-x   - ahanna hadoop            0 2017-03-07 14:23 /user/ahanna/gh_rc3_raw/year=2017


The tables that we are interested in are everything except the ones that have `raw` in their name because, well, they are raw and you can't eat raw fruits. From this we know that if we want data from 2012, we need to look in `gh_rc`, while for 2013, we need to look in `gh_rc` as well as `gh_rc2`. This information is useful for the line in the SQL file where you specify the table:

`FROM gh_rc`

If you want to select two tables (for 2013, for instance), you would have to write everything twice (like [here](https://github.com/amanabhishk/hadoop_guide/blob/master/examples/numeric_id.sql)). There is no way to select two tables at once (that I know of).

## Specifying the Search Parameters

This is the part where you specify what you are searching for. Here are some [examples](https://github.com/amanabhishk/hadoop_guide/tree/master/examples) which I think are quite self explanatory. Remember that using brackets is a good idea whenever you are unsure of the ordering. For example:

`(x AND y) OR z` would compute `(x AND y)` first, and then do the rest. In comparison, `x AND y OR z` is "riskier", unless you remember the default ordering of operators. Please let me know if this part is unclear.

## Using the same SQL file for Multiple Jobs

You can submit multiple jobs that would run consecutively in a single file. For example, see [this](https://github.com/amanabhishk/hadoop_guide/blob/master/examples/numeric_id.sql). There are two jobs in that file called `job1` and `job2`. The only thing to keep in mind while doing is that a semicolon `;` should separate the jobs, as you would notice at the end of line 5.