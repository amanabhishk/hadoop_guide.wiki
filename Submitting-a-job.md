In the following steps, we would be submitting a small test job.

### Setup
All of the steps in this section are to be done locally on your computer, and not the `cs` or `hadoop` server. If you're on a server. Entering `exit` would get you out.
1. Make a folder on *your* laptop where you will be keeping all the pull scripts.
1. Place this [test pull](https://raw.githubusercontent.com/amanabhishk/hadoop_guide/master/test.sql) in that folder. Save the file as is, do not change the extension (it should be `SQL` by default).
1. Change `your_username_goes_here` in the top of that file to your own username (like `aabhishek`). If you skim this file you would notice that it will look in the table (database) `gh_rc2` for the keyword `gun` on June 6, 2014. More on the contents of this script later.
1. Place [this script](https://raw.githubusercontent.com/amanabhishk/hadoop_guide/master/hsubmit) in the same folder. *Do not worry about the extension - there should be no extension*.
1. Open the script in some text editor - TextEdit/Sublime Text on Mac would work. Here too, change `your_username_goes_here` to your own username (like `aabhishek`). There is only one place - line 13 - which you will be editing in this step.
1. Back in your terminal, enter this `chmod +x hsubmit`. This gives the computer the permission to run `hsubmit` as a script. 

All the steps in this section need to be done just once - that is why it is titled "Setup". Now you are set to submit jobs. Next section would describe how to submit a simple job, and this is the part that you will be repeating.

### Submitting the job

1. From your terminal on *your* computer, move into the directory which you created earlier (`exit` from `cs` or `hadoop` server if you are floating in them. 
1. Enter `./hsubmit test.sql` in your terminal.
1. You will be asked to enter your password twice. That is okay - the first time it copies the `SQL` file to the cs server, and the second time it runs that `SQL` script from the hadoop server.
1. You would see some output, which would look like [this](https://raw.githubusercontent.com/amanabhishk/hadoop_guide/master/sample_output.txt).
1. Congratulations! The job is running. All the output on your screen will disappear when the pull is complete.