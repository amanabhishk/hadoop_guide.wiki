## Syntax Errors

If there is an error in the syntax of your SQL file, you would get to know right when you submit the job. That is, you would never see the percentage completion like below:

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

Instead, all output from your terminal would disappear and you would see the message `screen is terminating`. This means there is a mistake somewhere in the SQL file. This is probably the easiest bug to fix because the job never runs to begins with. **For other cases where the job is submitted, was running, but later it doesn't show up in `mapred job -list` and neither is there any output, see below**.

## Checking Output Log

The file `screenlog.0` on the cs server contains the output when the job is submitted, and can contain useful information on what the error was before the job crashed. Try to read and understand these errors, which would be at the end of the file right before the job crashed. You can see that `screenlog.0` exists by doing `ls` and opening the file with a software such as `vim` (do `vim screenlog.0`). There are plenty of resources on how to use `vim`.

## Server-end Issues

If you cannot do `ssh hadoop1` and its not an issue of not have permissions, then contact cs helpdesk. If there are some errors which look strange, let me know - these could be server-end issues too.

## Short Example Scripts

Looking at [these](https://github.com/amanabhishk/hadoop_guide/tree/master/examples) might be useful if you are confused about something.