[DPA]
## Nebula origins

As of 2016, I needed money.
My last NSF grant was running out.
I didn't have any brilliant new ideas for yet another NSF proposal,
and it probably wouldn't have been funded anyway.
I had gotten an infusion of money from some wacky Chinese guys,
Peter and Jason,
who wanted to make a crypocurrency based on BOINC,
but that only lasted a year or so.
I had to lay off Rom Walton and Charlie Fenton.

I briefly worked for Aaron Parson's HERA project,
but that was a bust; everything I wrote got discarded.

So I needed to find something to do.
There was one obvious possibility: finish SETI@home.
The front end was still churning away,
processing more data, further enlarging the already-bloated
Informix science database.
But we had no back end, and no plan for how to make one.
We'd given up on NTPKR.

I'd been preoccupied with BOINC for years,
and hadn't thought much about S@h.
When I did so, I was disturbed by the situation.
For years we'd been telling the world that we were searching for ET.
They believed us, and they contributed in lots of ways:
running S@h, paying the higher electric bills,
developing GPU versions of the client, and lots of other things.

But we weren't really doing SETI; we were just accumulating
a database of blips and beeps.
Probably all noise and RFI.
Maybe an ET signal was in there;
we had no way of finding it, and no plans to develop a way.

And we didn't tell anyone this.
We let people think that were patiently listening for ET,
when in fact we weren't listening at all.
The more I ruminated on this, the more pissed off I got,
at the situation, at myself, at all of us.

I guess it was understandable.
Keeping the front end going was a lot of work.
Everyone was busy; we were all working non-S@h stuff too.
Time went by.
There were no deadlines.
Donations kept dribbling in.
Inertia is a powerful thing.

So a fully-formed idea flashed into my head:
develop a back end for S@h, starting more or less from scratch,
with a brand new data architecture designed
for flexibility and - above all - speed.
It seemed like we'd need some form of cloud computing
to do this, so I called it Nebula.

I approached Dan Werthimer with this idea.
Dan - by tacit agreement of everyone - managed the money.
We'd been accumulating money in the SETI@home gift fund;
enough to pay me for a year or two.
Dan was immediately supportive of the idea.
I started drawing salary from the gift fund, and I got to work.

## Goals



## Data storage

The first issue was how we stored data - in particular detections.
We'd decided early on the store them in the Informix DB.
This was, in retrospect, a big mistake.
Reads and writes were slow, and managing the DB was a headache.

I decided to move the data out of the DB and into files.
There was

In most cases we'd need to read the detections in some order:
usually by increasing time, sometimes by frequency.
So ideally we wanted the files to be sorted by one attribute or the other.

Sorting TB-size files is not easy.
Computer scientists have come up with some fancy algorithms.
Unix provides an amazing program called 'sort' that embodies this work.
It looks at how much memory and disk your system has, and how many CPUs,
and it figures out the fastest way to sort a given file.

Flattening

## Back-end computing

Nebula was going to need a lot of computing power, and a lot of storage.
Using volunteer computing was out of the question - too much data,
and too-long turnaround time.

At first I looked at Amazon Web Services (AWS).
This cost money, but they gave academic projects a $5K credit.
There were two problems.
First, it was a pain in the ass to use.
Second, an undergrad who was helping me hardwired our Amazon key
into some code that he checked into the (public) git repo.
We came in the next day and our $5K credit was gone.

UC Berkeley had their own 'private' cloud.
I briefly looked at this, but it cost money too, even more than AWS.

I looked around more.
There were some clusters I could potentially use at other universities,
accessable via Globus.
UC had some IT people to help you do stuff like this.
I went there, and they tried to set up my Globus 'credentials'.
After an hour they hadn't succeeded.
It seemed that Globus was an arcane, Kafka-esque quagmire.

I told all this to Bruce Allen, who runs the Max Planck
gravitational-physics institute in Hanover and who created Einstein@home.
Turns out he also created a big (4000 node) cluster called Atlas.
He immediately offered to let me use Atlas for Nebula,
on the condition that his name be on the resulting papers.
This solved all my problems.
Atlas was exactly what I needed for Nebula, and it was extremely easy to use.

## Getting started

I started with the NTPKR code.
It had some logic that might be useful:
RFI removal and a bit of candidate-finding stuff.
I wanted to adapt this code rather then rewrite it.

Eric had developed a system that took an SQL schema
and auto-generated a bunch of C++ code to parse DB rows into C++ objects,
and to convert these to and from XML.
I ran NTPKR with a profiler and found that there was lots of overhead
related to C++ classes: tons of constructors and destructors.

In the NTPKR code, each C++ file included a 'master include file'
that included everything under the sun.
This meant that everything depended on everything,
including (for example) Informix stuff.

My plan was to transform NTPKR into 'NTPKR Lite',
which would compute the same results but

* Got its data from flat files rather than Informix.
* Used flat structs rather than nested classes.
* Didn't use a master include file;
each C++ included only the .h files that it actually needed.

I think this was a good approach.
It took me a couple of months to develop NTPKR Lite.
It was pretty hard; it was like doing brain surgery.
In the end, I code with the right architecture for moving forward,
and for which I had confidence in its correctness.
