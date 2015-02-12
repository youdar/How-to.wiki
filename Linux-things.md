# Linux basic commands

[Linux in 10 minuts](http://www.google.com/url?q=http%3A%2F%2Ffreeengineer.org%2FlearnUNIXin10minutes.html&sa=D&sntz=1&usg=AFrqEzdGt3NFUSl_SF8K8pmTcehJ6Na2dw)

[Basic linux commads](http://www.google.com/url?q=http%3A%2F%2Fmanuals.bioinformatics.ucr.edu%2Fhome%2Flinux-basics%23TOC-Syntax-for-this-manual&sa=D&sntz=1&usg=AFrqEzdNhE0a6tFUaRjiB8v37s6iGNm33g)

## Some basic linux commands:
* `ctrl-z` - suspends a job
* `jobs` - list the current jobs
* `fg` - resume the job that's next in the queue
* `fg [number]` - resume job [number]
* `bg` - Push the next job in the queue into the background
* `bg [number]` - Push the job [number] into the background
* `kill %[number]` - Kill the job numbered [number]
* `kill -[signal] %[number]` - Send the signal [signal] to job number [number]
* `pkill -u username` - Kill all processes of a user
* `ls -1 | wc -l`      List the number of files in a folder

Search for a string in many tgz files
* `find . -name "*.tgz" | xargs zgrep -a ncs_from`

Without the xargs zgrep will only look at the names of the files passed, not in them

# Working form Windows

