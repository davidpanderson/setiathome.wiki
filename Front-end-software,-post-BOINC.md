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

## The transition to BOINC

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
