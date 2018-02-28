### Merge the output and create a `csv` file.

The output from `test.sql` is now on the hadoop server. It is not in `csv` format - its scattered into tiny files. This is how you get the final output - as a csv file:

1. Get onto the hadoop server.
1. `hadoop fs -getmerge gun gun.csv`
1. If you did `ls` you will see `gun.csv` in the cs directory now.

Note:
* `gun` is the name of the raw output from the pull. The name of the raw output is mentioned in the top line of `test.sql`
* `gun.csv` is the name of the merged, final output. You can name this anything - `anything.csv` would work too.

### Move the output to your computer

1. Open terminal on your laptop and navigate into the directory where you want the output to be.
1. `scp username@tdc1.cs.wisc.edu:~/gun.csv .` (note the period at the end) where `username` is your username.
1. The csv file should be on your laptop! Check with `ls`. Open it with some editor. It will be scrambled and columns won't be labelled, but the name of this wiki is *Hadoop guide* so you're on your own now. Bye.