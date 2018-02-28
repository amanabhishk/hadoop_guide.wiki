To actually submit a job, view datasets that are available, etc., we would actually need to `SSH` again - this time into the `hadoop` server.

1. `ssh hadoop1` *from inside the cs server*
2. No password would be asked, and you would see something like `username@hadoop1$` right next to the cursor.

You're in! This space that you're in is a bit different. Commands that we learnt change a bit in the following way:
* `ls`: `hadoop fs -ls`
* `mkdir`: `hadoop fs -mkdir`

Essentially, commands work the same as before, but with a `hadoop fs -` prefixed to them. **If you did not prefix `hadoop fs -`, the commands would output and work as if you were on the cs server**. That is convenient, because then you can just stay on the hadoop server, and depending on what you want to do use the prefix or not.