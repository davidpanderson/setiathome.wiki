---
[DPA]
In early 2000 S@h had a problem: the client was monolithic,
so each time we wanted to change the data analysis code
we had to release a new client version,
and volunteers had to manually download and install it.

Did we force them to do so by not accepting results from old clients?
I don't remember.
But each time we released a new version we lost a fraction of volunteers.

Thus we wanted a client that could automatically download
new versions of the science logic, with no user involvement.
This was going to be a lot of work.

I had another problem: the company I had worked for (Tunes.com) folded,
and I was out of a job.

A potential solution to both problems popped up.
Three guys approached me; they were doing a startup company
to build a volunteer computing infrastructure, and monetize it.
They wanted me to be CTO.
They would let S@h use their infrastructure for free
(the details were unclear; e.g. would we give them our user email addresses?).

I had misgivings; to be brutally honest,
the guys were not the sharpest I had ever met.
But I agreed to work for them.

I pitched the idea to the S@h guys (Dan, Eric, Jeff, Matt).
They had misgivings too, but agreed to give it a try.

I wrote a basic volunteer computing infrastructure for UD.
It borrowed some ideas from S@h, like the shared-memory job buffer.
But it was more general:

* It could dynamically download programs.
* Jobs could have multiple input and output files.
* It used XML for storing status and configuration.

I got SETI@home working on this platform.
But in 2002 things soured between me and UD;
the deal with S@h was called off,
and UD later sued me, claiming that I had stolen
their 'trade secrets' and used them in BOINC.
Details are [here](https://continuum-hypothesis.com/software.php#ud).
---
