[Anderson]

In early 2000, S@h had a problem: the client was monolithic,
so each time we wanted to change the data analysis code,
we had to release a new client version,
and volunteers had to manually download and install it.

I don't remember if we forced them to do so
by not accepting results from old clients.
In any case,
each time we released a new version, we lost a fraction of volunteers.

Thus we needed a client that could automatically download
new versions of the science logic, with no user involvement.
Developing this was going to be a lot of work.

I had another problem: the company I had worked for (Tunes.com) folded,
and I was out of a job.

A potential solution to both problems popped up later that year.
Three guys (from Texas; formerly at Dell and Intel)
approached me; they were doing a startup company
to build a volunteer computing infrastructure,
and monetize it by selling computing power.
They wanted me to be CTO.
They would let S@h use their infrastructure for free
(the details were unclear; e.g. would we give them our user email addresses?).

I had misgivings; to be honest,
they were not the sharpest tools in the shed.
But I agreed to work for them.

The company was initially called Ethergent,
later changed to United Devices (UD).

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
the deal with S@h was called off.
I started working on BOINC.
UD sued me, claiming that I had stolen
their 'trade secrets' and used them in BOINC.
Details are [here](https://continuum-hypothesis.com/software.php#ud).

UD was a waste of time for me and S@h.
But there was a silver lining:
it gave me more practice writing volunteer computing software.
S@h Classic was my first try, UD was my second try,
and BOINC was my third try; and third time is supposedly a charm.

[Anderson]

In Jan 2002, after the [[United Devices]] debacle, I started work on BOINC.
My goal was to make a software infrastructure not just for S@h,
but for any computational science project:
in essence, the Big Science idea that Dave Gedye and I had at the outset,
but with no centralized component.
Projects using BOINC would operate independently,
each with its own server and database.

By that point we had a lot of experience with volunteer computing.
We'd run into various problems, and solved most of them,
but sometimes in half-assed ways.
In BOINC, I tried to solve these problems in general and complete ways.

## Result validation

Some S@h results were wrong.
There were two sources of errors:

* Some users 'overclocked' their CPUs,
increasing the clock rate to boost performance.
Sometimes this caused bit errors,
and often these showed up first in floating-point results:
the system wouldn't crash, but it would produce wrong numbers.

* Some users figured out how to get credit for results
without doing any computing at all;
e.g. sending back old result files with the headers modified.
They did this in a (pointless, seems to me) attempt to boost their position
on user or team leader boards.

BOINC used job replication to detect both things.
It would run each job on two different computers, and compare the results.
If they matched, it would accept them as correct.
Otherwise it would create a 3rd copy of the job, run it,
and compare it to the first two.
If necessary, it would make more replicas until a 'quorum'
of matching results was found.

This cut net computing power in half.
At first this was OK because we had an excess.
Later I made a smarter 'adaptive replication' policy
that tapered off replication for hosts that had
returned lots of validated results.

## Credit

'Credit' is a measure of how much work a computer (or user, or team) has done.
S@h showed this in various forms on the web site:
in particular, the 'leader boards' showing the biggest contributors.
This created a competition that some users took very seriously.

Originally, S@h's unit of credit was the workunit.
But there was a problem with this:
some workunits took a lot longer than others.
Users would 'cherry-pick' the short ones
by downloading a bunch of workunits,
then aborting the ones that hadn't finished after a few seconds.

Furthermore, when S@h switched to BOINC,
there were lots of other projects using BOINC.
Volunteers could freely move between projects,
and they could run several at a time.
I encouraged this;
I wanted to BOINC to be a dynamic ecosystem,
with lots of science projects competing for computing power.

In particular, I wanted to avoid a situation where
volunteers would 'lock in' to a particular project in
order to preserve their position on its leader boards.
I added features to BOINC where users and hosts had
'cross-project IDs', and sites like BAM! could
import credit statistics from all projects,
and show cross-project leader boards.

So we needed a notion of credit that estimated
the amount of computation done by a job.
We wanted this to have two properties:

* A given job run on different processors - including GPUs -
should get about the same credit.
* A given processor - CPU or GPU - should produce about the same
credit per day across different projects.

Since most scientific computing is floating-point (FP) intensive,
I defined credit in terms of FP operations.
The unit - a 'Cobblestone', name after Jeff -
is defined so that a 1 GFLOPS computer running for 1 day gets 200 units.
We measured the CPU's FP speed by running the Whetstone benchmark on it.

However, it turned out to be way tricker than this,
especially when you add GPUs.
I developed
[an algorithm](https://github.com/BOINC/boinc/wiki/CreditNew)
with various dynamically determined scaling factors.
Everyone bitched and moaned about it,
and some BOINC projects refused to us it.
But so far no one has proposed anything better.

## Server scaling

The S@h server had to do lots of stuff:
split data, accept network connections from client
(sometimes 100s per second) and send them jobs,
upload and download files, serve web pages, and so on.
And there was an Informix database behind all of this.

When our user base soared to ~1M, we had to scramble to
get the server to work fast enough:
adding new computers, rewriting software, etc.

I had lofty ambitions for BOINC;
I wanted it to handle projects with 10M users or more.
I designed the server architecture accordingly.
Its various functions were divided into programs
that could run on separate computers:
work generator, transitioner, scheduler, validator, assimilator,
file upload handler, and so on.
Those that dealt with jobs - like the transitioner -
could be further spread across N computers,
based on the ID mod N of the job database record.

All this came in handy for S@h,
though it led to a computer zoo that was hard to administer,
and had poor reliability because a hang or crash of one computer
tended to bring everything down.

## Moving SETI@home to BOINC

Converting the science code was easy;
we factored it out of the original client,
and added BOINC API calls for initialization and checkpointing.

Eric developed a validator.
This was tricky because we realized - as did other projects -
that different processor types or libraries could produce
slightly different but equally valid results for a given job.
Eric figured out appropriate tolerance factors.
Fortunately (unlike e.g. molecular simulations) the S@h calculation
is numerically stable, so the variations are bounded.

I took the opportunity to update the graphics.
The basic idea stayed the same:
show the time/frequency/power plot,
the Gaussian curve fit, etc.
But I used the OpenGL library to make everything real 3-D,
and to have it slowly rotate around.

Since the science and graphics code were now in separate processes,
we needed a way to efficiently convey data.
I used shared memory for this.

## Anonymous platform

Some users were interested in getting S@h to
run as fast as possible on their computers.

PCs generally had Intel-compatible processors.
Some of these were made by AMD.
Intel and AMD chips had the same basic instruction set,
but each company added extra instructions
to accelerate things like video decompression.
It turned out that some of these instructions could be
used to speed up discrete Fourier transforms,
which were the bulk of S@h's computing.

We weren't in a position to make different versions of the client
for lots of CPU models;
we distributed a generic version that would run anywhere.

But we had made the client source code public.
Enterprising users started building it with compiler options
to use the features of their CPU.

Also, GPUs became widespread in the 2000s,
and GPU libraries for things like DFT became available.
Users developed versions of S@h that used GPUs.
This was a big deal: the speedup was something like 10X.

From our point of view, this activity was great,
since it gave us more computing power.
We wanted to make it easier for users to use their own versions,
and for BOINC (and us) to know about them.

So I added a mechanism to BOINC called 'anonymous platform'.
Users could add their own client versions,
and write config files describing them
(like what GPU they used, how many CPUs, etc.).

Scheduler requests included a list of the user-supplied versions.
The scheduler, instead of telling the BOINC client to use an official version,
told it which user-supplied version to use.
This had lots of scheduling-related advantages.

To help users develop custom versions,
we provided a 'sample workunit', together with the desired output file.

## Revisions to the S@h app

From 2000 to 2020, the volunteer base shrank continuously,
from ~800K down to maybe 40K people
(the number of computers was maybe 40% larger,
since lots of users had multiple computers).
But because PC were getting faster, and there were more GPUs,
our computing power increased.
The rate at which we recorded data stayed the same,
so the available computing power per WU increased.

If we did nothing, users would see an increasing number of
'no work available' messages.
If their computer was attached only to S@h,
it would be idle for an increasing fraction of the time.

The environmentally responsible thing to do probably
would have been to let this happen.
But that would anger some users, and they might stop donating to S@h.
Instead, we made a sequence of changes to the S@h app
to use more computing power,
mostly by increasing the number of chirp rates used in coherent integration.
