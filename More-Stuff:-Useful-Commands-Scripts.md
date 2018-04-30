## Useful Commands/Scripts

### `groupmerge` usage

`[user@hadoop1]$ groupmerge DIR FILE_PREFIX MAX`

`DIR`: `hadoop` directory where the job outputs are located

`FILE_PREFIX`: the non-changing part of file name

`MAX`: maximum number of the changing part of file 

example: to iterate over `hadoop fs -getmerge output/part[x] part[x].csv`, where `x` is from 3 to 8, use 

`getmerge output part 3 8` 

### `hsubmit` usage

`$ hsubmit script.sql`

### Miscellaneous

Random sampling a table: `from gh_rc TABLESAMPLE (10 PERCENT)`

`hadoop fs -rm -r -skipTrash directory_to_delete`

To list running jobs `mapred job -list`

To kill a running job `mapred job -kill {jobID}`

Display storage status `hadoop fs -df -h`

Fields in the dataset:

    0 tweet id
    1 created at
    2 user id
    3 user name
    4 user handle
    5 user description
    6 followers
    7 friends
    8 verified
    9 geo type
    10 coordinates
    11 tweet
    12 retweet id
    13 retweet created at
    14 retweed user id
    15 retweet user name
    16 retweet user handle
    17 retweet user description
    18 retweet user followers
    19 retweet user friends
    20 retweet user verified
    21 retweet geo type
    22 retweet coordinates
    23 retweet

## Hadoop Documentation

https://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-common/FileSystemShell.html 

## Table details

	$ hdfs dfs -ls /user/ahanna/gh*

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

**Note** For the same years appearing in multiple tables there is no difference, just a bug fux or a follow up on changed Twitter API. But `gh_rc3` adds a field for quoted tweets. Replace `retweeted_status` with `quoted_status`.

End of August, 2013 is when `gh_rc` ends and `gh_rc2` begins. See the .jpeg file.

## Troubleshooting

### User-end Issues

Keep an eye on temp files should they get too large `ls -lSah /tmp/aabhishek/`

### Server-end Issues

**The following type of errors should resolve themselves, else contact lab@cs.wisc.edu**

----

not being able to `ssh hadoop1` `ssh hadoop2` 

----

`FAILED: SemanticException Unable to fetch table gh_rc2` on running a `SQL` script

----

	$ hive

	show tables;

	Unable to determine Hadoop version information.

	'hadoop version' returned:

	OpenJDK 64-Bit Server VM warning: Insufficient space for shared memory file: /tmp/hsperfdata_aabhishek/25592 Try using the -Djava.io.tmpdir= option to select an alternate temp location. Hadoop 2.0.0-cdh4.4.0 Subversion file:///data/1/jenkins/workspace/generic-package-rhel64-6-0/topdir/BUILD/hadoop-2.0.0-cdh4.4.0/src/hadoop-common-project/hadoop-common -r c0eba6cd38c984557e96a16ccd7356b7de835e79 Compiled by jenkins on Tue Sep 3 19:33:17 PDT 2013 From source with checksum ac7e170aa709b3ace13dc5f775487180 This command was run using /usr/lib/hadoop/hadoop-common-2.0.0-cdh4.4.0.jar

----

	$hive

	hive> show tables;

	FAILED: Error in metadata: java.lang.RuntimeException: Unable to instantiate org.apache.hadoop.hive.metastore.HiveMetaStoreClient

	FAILED: Execution Error, return code 1 from org.apache.hadoop.hive.ql.exec.DDLTask

----

	Logging initialized using configuration in file:/etc/hive/conf.dist/hive-log4j.properties

	Hive history file=/tmp/aabhishek/hive_job_log_6051acf9-70c9-4b84-a35e-85a664e72c37_1633331969.txt

	Total MapReduce jobs = 3

	Launching Job 1 out of 3

	Number of reduce tasks is set to 0 since there's no reduce operator

	Starting Job = job_201702141309_1352, Tracking URL = http://hadoop1.cs.wisc.edu:50030/jobdetails.jsp?jobid=job_201702141309_1352

	Kill Command = /usr/lib/hadoop/bin/hadoop job  -kill job_201702141309_1352

	Ended Job = job_201702141309_1352 with errors

	Error during job, obtaining debugging information...

	Job Tracking URL: http://hadoop1.cs.wisc.edu:50030/jobdetails.jsp?jobid=job_201702141309_1352

	FAILED: Execution Error, return code 2 from org.apache.hadoop.hive.ql.exec.MapRedTask

	MapReduce Jobs Launched:

	Job 0:  HDFS Read: 0 HDFS Write: 0 FAIL

	Total MapReduce CPU Time Spent: 0 msec