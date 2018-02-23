In the following steps, we would be submitting a small test job.

### Setup

1. Make a folder on *your* laptop where you will be keeping all the pull scripts.
1. Place this [test pull](https://raw.githubusercontent.com/amanabhishk/hadoop_guide/master/test.sql) in that folder. Save the file as is, do not change the extension (it should be `SQL` by default).
1. Change `your_username_goes_here` in the top of that file to your own username. If you skim this file you would notice that it will look in the table (database) `gh_rc2` for the keyword `gun` on June 6, 2014. More on the contents of this script later.
1. Place [this script](https://raw.githubusercontent.com/amanabhishk/hadoop_guide/master/hsubmit) in the same folder. *Do not worry about the extension - there should be no extension*.
1. Open the script in some text editor - TextEdit/Sublime Text on Mac would work. Here too, change `your_username_goes_here` to your own username.

### Submitting the job

1. From your terminal, move into the directory which you created earlier.
1. Enter `./hsubmit test.sql` in your terminal.
1. You will be asked to enter your password twice.
1. You would see some output, which would look like [this](https://raw.githubusercontent.com/amanabhishk/hadoop_guide/master/sample_output.txt).
1. That's it! The job is running. All the output will disappear when the pull is complete.