# State of the code

There are numerous [known issues](https://github.com/sticky/box-sync/milestones/1.0) that really need to be addressed before this script could be considered "good to go."  It does what it needs to do, but it takes some hand-holding to make it do its job.

Right now the parts of the code are a bit of a mess.  It was a learning project (let's try making a command line tool with Node!) written as quickly as possible to do an important task, so there are cases where you see code written in "node"/async style and code written in "was originally a typical synchronous style but eventually got massaged into using callbacks" style.
