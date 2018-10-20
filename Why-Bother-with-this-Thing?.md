What do you do when you don't want to write
[bash](https://github.com/php-build/php-build/blob/master/bin/php-build),
your `.bash_profile` already has more aliases than you can manage, and
yet you still find it silly to be going to the same [old documentation
websites](https://www.postgresql.org/docs/9.5/static/backup-dump.html)
for things you are certain you once knew how to do?

Well, you can write a script in something other than
bash to automate the precise command line invocation
that you used to accomplish a task. But when you
move to a different project, how can you take your
scripts with you? Why not design your scripts
to be robust enough so that they are conventional?

Why can't a [Stackoverflow question's
answer](https://stackoverflow.com/questions/4210042/how-to-exclude-a-directory-in-find-command)  be captured in a form that can be configured and called by you
(or someone who was in your position before), so that you don't have
to enter the same question into
Google again
later down the road?

Why make a browser bookmark if you can skip the browser entirely?
It's not like the browser bookmark can compile the answer into machine
code for you, anyway.

If someone turns the answer into a programmed tool, what if your IDE
is no better than the command line when it comes to invoking it?

I created cknife to have a set of scripts to fall back on when
confronted with the above encounter I've been having for years. cknife
is a toolset that encapsulates common command line expressions that
developers use when at work.

I've never used [chef](https://www.chef.io), but were I to grow
cknife, I wouldn't be surprised to see it overlap with it.

cknife can be used for system administration, but it can also be used
to aid developers as they move their attention through
different toolsets during work. Opportunities
for shortcuts and automation consistently arise
while developing.