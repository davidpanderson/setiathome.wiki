[DPA]

In Jan 2002 I started work on BOINC.
My goal was to make a software infrastructure not just for S@h,
but for any computational science project.
In essence, the Big Science idea that Dave Gedye and I had at the outset,
but with no centralized component.
Projects would operate independently, each with its own server and database.

By that point we had a lot of experience with volunteer computing.
We'd run into various problems, and solved most of them,
but sometimes in half-assed ways.
BOINC sought to solve these in general and complete way.

## Result validation

Some S@h results were wrong.
There were two sources of this:

* Some users 'overclocked' their CPUs,
increasing the clock rate to boost performance.
Sometimes this caused bit errors,
and often this showed up as floating-point errors:
the system wouldn't crash, but it would produce wrong numbers.

* Some users figured out how to send back results
without doing any computing at all;
e.g. sending back old result files with the headers modified.
They did this in a (pointless, seems to me) attempt to boost their position
on user or team leader boards.

BOINC used job replication to detect both things.
It would run each job on two different computers,
and compare the results.
If they matched, it would accept them as correct.
Otherwise it would create a 3rd copy of the job, run it,
and compare it to the first two.
If necessary, it would make more replicas until a 'quorum'
of matching results was found.

This cut effective computing power in half.
At first this was OK because we had an excess.
Later I made a smarter 'adaptive replication' policy
that tapered off replication for hosts that had
returned lots of validated results.

## Credit

Originally, S@h's unit of computing was the workunit.

## Server scaling

## Moving SETI@home to BOINC

Converting the science code was pretty easy;
we factored it out of the original client,
and added BOINC API calls for initialization and checkpointing.

Eric developed a validator.
This was tricky because we realized - as did other projects -
that different processor types or libraries could produce
slightly different but equally valid results for a given job.
Eric figured out appropriate tolerance factors.
Fortunately (unlike e.g. molecular simulations) the


I took the opportunity to update the graphics.
The basic idea stayed the same:
show the time/frequency/power plot,
the Gaussian curve fit, etc.
But I used the OpenGL library to make everything 3-D,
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
but each company added some extra instructions
to accelerating things like video decompression.
It turned out that some of these instructions could be
used to speed up discrete Fourier transforms,
which were the bulk of S@h's computing.

We weren't in a position to make different versions of the client
for lots of CPU models;
we distributed a generic version that would run anywhere.

But we had made the client source code public.
Enterprising users started building it with compiler options
to use the features of their CPU.

Also, GPUs became widespread,
and GPU libraries for things like DFT became available.
Users developed versions of S@h that used GPUs.
This was a big deal: the speedup was something like 10X.

From our point of view, this activity was great,
since it gave us more computing power.
We wanted to make it easier for users to use their own versions,
and for us to know about them.

So I added a mechanism to BOINC called 'anonymous platform'.
Users could add their own client versions,
and write config files describing them
(like what GPU they used, how many CPUs, etc.).

Scheduler requests included a list of these versions.
The scheduler, instead of telling the BOINC client to use an official version,
told it which 'anonymous platform' version to use.
This had lots of scheduling-related advantages.

To help users develop custom versions,
we provided a 'sample workunit', together with the desired output file.

## Revisions to the S@h app

From 2005 to 2020, the volunteer base shrank continuously,
from ~250K down to maybe 40K.
But because PC were getting faster, and there were more GPUs,
our computing power increased.
The rate at which we recorded data stayed the same,
so the available computing power per WU increased.

If we did nothing, users would see an increasing number of
'not work available' messages.
If their computer was attached only to S@h,
it would be idle for an increasing fraction of the time.

The environmentally responsible thing to do probably
would have been to let this happen.
But that would anger some users, and they might stop donating to S@h.
So instead, we made a sequence of changes to the S@h app
to use more computing power,
mostly by increasing the number of chirp rates
used in coherent integration.
