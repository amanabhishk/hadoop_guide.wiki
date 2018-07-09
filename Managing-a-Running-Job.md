## "Exiting" from a Submitted Job

Once you submit a job and start seeing something like:

    Logging initialized using configuration in file:/etc/hive/conf.dist/hive-log4j.properties
    Hive history file=/tmp/aabhishek/hive_job_log_c1bce8d6-5daa-4927-9ac4-a716a2b3f06b_507858846.txt
    Total MapReduce jobs = 3
    Launching Job 1 out of 3
    Number of reduce tasks is set to 0 since there's no reduce operator
    Starting Job = job_201802021028_0174, Tracking URL = http://hadoop1.cs.wisc.edu:50030/jobdetails.jsp?jobid=job_201802021028_0174
    Kill Command = /usr/lib/hadoop/bin/hadoop job  -kill job_201802021028_0174
    Hadoop job information for Stage-1: number of mappers: 26; number of reducers: 0
    2018-02-16 13:35:44,446 Stage-1 map = 0%,  reduce = 0%
    2018-02-16 13:35:54,502 Stage-1 map = 2%,  reduce = 0%
    2018-02-16 13:35:55,511 Stage-1 map = 11%,  reduce = 0%
    2018-02-16 13:35:56,524 Stage-1 map = 17%, reduce = 0%, Cumulative CPU 52.29 sec

 you can either close your terminal window (that will not kill the job) or press <kbd>Ctrl</kbd> + <kbd>a</kbd> followed by <kbd>d</kbd>. Essentially, once the job is submitted the way in which you close things doesn't matter. The job is not running on your laptop, so you can close that too unless you want to see the percent completion and you know that the job won't take that long.

## Checking if the Job is running or is complete

You can ssh into hadoop and check if your job is running by doing:

`mapred job -list`

Which would show you something like:

    $ mapred job -list
    
    3 jobs currently running
    JobId	State	StartTime	UserName	Priority	SchedulingInfo
    job_201804201535_0452	1	1529536111893	aabhishek	NORMAL	NA
    job_201804201535_0455	1	1529616541563	aabhishek	NORMAL	NA
    job_201804201535_0498	4	1530079836201	ahanna	        NORMAL	NA

This shows that 3 jobs are running right now, from 2 users (`aabhishek` and `ahanna`). It is good practice to keep track of your job number when you are running more than one. 

If doing `mapred job -list` does not list your job, it could mean that your job completed or crashed. In the former case, you would be able to see the output you expect by doing `hadoop fs -ls`, and in the latter you won't see anything.

## Terminating a running Job

You need the `JobID` of the job you want to terminate. This can be obtained from `mapred job -list`. For example:

    $ mapred job -list
    
    3 jobs currently running
    JobId	State	StartTime	UserName	Priority	SchedulingInfo
    job_201804201535_0452	1	1529536111893	aabhishek	NORMAL	NA
    job_201804201535_0455	1	1529616541563	aabhishek	NORMAL	NA
    job_201804201535_0498	4	1530079836201	ahanna	        NORMAL	NA

To terminate the job at the top, I should do:

`mapred job -kill job_201804201535_0452`