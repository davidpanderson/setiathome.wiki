[DPA]
## Nebula origins

As of 2016, I needed money.
My last NSF BOINC grant was running out.
I didn't have any brilliant new ideas for yet another NSF proposal,
and it probably wouldn't have been funded anyway.
I had gotten an infusion of funds from some zealous Chinese guys,
Peter and Jason,
who wanted to make a cryptocurrency based on BOINC,
but that money only lasted a year or so.
I had to lay off Rom Walton and Charlie Fenton.

I briefly worked for Aaron Parson's HERA project,
but that was a bust; the collaborators at U. Washington
immediately discarded everything I wrote.

So I needed to find something to do.
There was one obvious possibility: finish SETI@home.
The front end was still churning away,
processing more data, further enlarging the already-bloated
Informix science database.
But we had no back end, and no plans for how to make one.
We'd given up on NTPKR.

For years, I'd been preoccupied with BOINC
and hadn't thought much about S@h.
When I finally did so, I was disturbed.
For years we'd been telling the ~1M volunteers that we were searching for ET.
They believed us,
and they contributed in lots of ways:
running S@h, paying the higher electric bills,
developing GPU versions of the client, and lots of other things.

But we weren't really doing SETI; we were just accumulating
a database of blips and beeps, probably all noise and RFI.
Maybe an ET signal was in there;
we had no way of finding it, and no plans to develop a way.

And we didn't tell anyone this.
We let people think that were patiently listening for ET,
when in fact we weren't listening at all.
The more I ruminated on this, the more pissed off I got:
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
It seemed like we'd need some form of cloud computing to do this,
so I called it Nebula.

I approached Dan with this idea.
Dan - by tacit agreement of everyone - managed our money.
We'd been accumulating money in the SETI@home gift fund;
enough to pay me for a year or two.
Dan was immediately supportive of the idea.
I started drawing salary from the gift fund, and I got to work.

## Goals

The back end involved lots of algorithms.
In some cases - like frequency-zone RFI removal -
we had an idea of how to do it.
But for everything else, we were pioneering.
No one had done anything like S@h before,
with all the detection types, chirp rates etc.

In situations like this, you never get it right the first time.
You try something, do the back end processing, and look at the results.
They're not right.
You change a parameter, or tweak an algorithm,
or throw it out and try something new.
This cycle might repeat scores or hundreds of times.

The length of the cycle is critical.
NTPRK would have taken years to do a single run.
After a few cycles we'd all be dead.

In some cases you can do only a small part of the processing
to see what's going on.
But in general you have to do the whole thing.

So Nebula had an ambitious goal:
do the entire back-end processing in one day.
We didn't quite achieve this; we got it down to maybe 2.5 days.
But this was fast enough that we could iterate on the algorithms many times.

## Blog

Another thing I decided early on:
I wanted the development of Nebula to be visible to the public.
So I maintained a blog, as a S@h message board.
Every few weeks, or whenever we'd made some progress, I'd write an article.
These were technical; I didn't dumb anything down.
In part they were for my own benefit:
to organize my thoughts, and explain the factors that
went into our decisions.

A lot of S@h users read the blog;
most of the entries had thousands of views.
Users could add comments or questions.
I generally didn't have time to reply to these,
but there were some discussions among users.

The blog describes all the mistakes we made,
and all the rabbit holes we went down.
When we realized that almost all of our 128K spikes
were meaningless because of telescope motion, I wrote about it.
Users were, while not exactly angry,
disappointed that a lot of their computing was wasted.

## Getting started

I started with the NTPKR code.
It had some code that might be useful:
RFI removal and a bit of candidate-finding stuff.
I wanted to adapt this code rather then rewrite it.

Eric had developed a system that took an SQL schema
and auto-generated C++ code to parse DB rows into C++ objects,
and to convert these to and from XML.
He used this in NTPKR.
I ran NTPKR with a profiler and found that there was major overhead
related to nested C++ classes: lots of constructors and destructors.

In the NTPKR code, each C++ file included a 'master include file'
that included everything under the sun.
This meant that everything depended on everything else,
including (for example) Informix stuff.

My plan was to transform NTPKR into 'NTPKR Lite',
which would produce the same results but would

* get its data from flat files rather than Informix;
* use flat structs rather than nested classes;
* not use a master include file;
each C++ file included only the .h files that it actually needed.

I think this was a good approach.
It took me a couple of months to develop NTPKR Lite.
It was pretty hard; the NTPKR code was big and complex,
and modifying it was like doing brain surgery.
In the end, I had code with the right architecture for moving forward,
and for which I had confidence in its correctness.

## Data storage

At the start of S@h we had decided to stored detections (spikes etc.),
along with everything else, in the Informix DB.
This was, in retrospect, a mistake.
Managing the giant DB was a headache.
DB reads and writes were slow; that was the main bottleneck in NTPKR.

So in Nebula, I decided to move all the data out of the DB and into
(Unix flat) files.
That way I could customize data access and make it as fast as possible.

Nebula needs to access detections in two ways:

* Sometimes we need to read them sequentially in some order:
e.g. by increasing time, or by frequency.
In this case we want the files to be sorted by that attribute.

* Sometimes we need random access: 
e.g. to enumerate the detections in a given pixel.

It's not easy to sort a TB-size file quickly.
Computer scientists have come up with efficient sorting algorithms.
Unix provides a great program called 'sort' that embodies this work.
It looks at how much memory and disk your system has, and how many CPUs,
and it figures out the fastest way to sort a given file.

Our data was entirely numeric.
I could store it in text form,
or in binary, which is more compact and more efficient to read and write.
But 'sort' only works with text files, so I went with that.

For the random-access case, I wrote a program that takes
file sorted on some attribute,
and builds an 'index file' that maps attribute values
to positions in the data file.
This way I could, e.g., read all the spikes in a given pixel
with just a couple of disk reads.

I also sped up data access by 'flattening' the structure of the data.
The S@h DB had a hierarchy of tables:

* tape: includes beam number and 'redundant' flag
* workunit group: includes angle range
* workunit
* result
* detection

Rows in a given table contains the ID of a row in the next table up.
To see if a result is redundant,
you need to fetch a workunit record, then a workunit group record,
then a tape record.
Each of these is a (slow) DB access.

Nebula eliminates these accesses.
A program 'digest' works from the top down, producing
binary files that, for example, map result ID to beam number.
Other programs (like RFI removal) memory-map these files,
and can find a detection's beam number with
(usually) a single memory reference.

## Back-end computing

Nebula was going to need a lot of computing power, and a lot of storage.
Using volunteer computing was out of the question - there was too much data,
and the turnaround time would be too long.

At first I looked at Amazon Web Services (AWS).
This costs money, but they gave academic projects a $5K credit.
There were two problems with AWS.
First, it was a pain in the ass to use.
Second, an undergrad who was helping me hardwired our Amazon key
into some code that he checked into the (public) git repo.
The next day our $5K credit was gone.

UC Berkeley had its own 'private' cloud.
I briefly looked at this, but it cost money too - even more than AWS.

I looked around some more.
There were some clusters I could potentially use at other universities,
via Globus (Grid software).
UC had some IT people assigned to help you do stuff like this.
I went there, and they tried to set up my Globus 'credentials'.
After an hour they hadn't succeeded.
It seemed that Globus was an arcane, Kafka-esque quagmire.

I told all this to Bruce Allen, who runs the Max Planck
gravitational-physics institute in Hanover, and who created Einstein@home.
Turns out he also created a big (4000 node) cluster called Atlas.
He immediately offered to let me use Atlas for Nebula,
on the condition that his name be on the resulting papers.
This solved all my problems.
Atlas was exactly what I needed for Nebula, and it was extremely easy to use.

## Birdies

## R-trees

A common situation in Nebula: you have a large number N of detections -
maybe a million or so.
You need to find the subset of these that lie in
particular ranges of time and frequency.
The number of these, M, is typically much smaller, like maybe 10.

You could scan through the entire set; that would take O(N) time.
And we have to do this for each of the N detections.
Too slow.

When I ran into this, I figured there must be an algorithm
that would find the subset way faster, like O(M) rather than O(N).
And there was.
It was called R-trees.
There were a few implementations of R-trees.
I used the one from the Boost library.

Getting Nebula to go fast would have been impossible without R-trees,
and it would have taken me a long time to implement them myself.
So hats off to Boost.

However, there was (I think) a bug in the Boost implementation:
when the number of items in the R-tree exceeded some limit,
all of a sudden the performance plummeted.
I was able to work around this by, for example in RFI code,
dividing the detections by frequency
and using 2000 (slightly overlapping) R-trees instead of one big one.

## Visualizations

It was immediately clear that we needed visualizations
of both the input to 

## A period of productivity

In 2018 the basics of Nebula were in place.
I had moved the S@h data to Atlas.
The basic parts of Nebula were working.
I could do Nebula run and ship the results
(e.g. the RFI-cleaned detections, and the candidates) back to UCB,
in a day or two.
Eric and Dan could look at the waterfall plots
and evaluate the results,
e.g. find RFI that our algorithms had missed.

This ushered in a period of rapid (and for me very enjoyable) progress.
We had a weekly meeting in Campbell Hall - Tuesdays at 2? I forget.
We had a big screen for looking at graphs and web pages,
and a white board for drawing diagrams.

For the first time in a while, we were making real progress.
There was brainstorming.
Everyone got involved.
It was fun.

At the end of each meeting, I'd have a laundry list of changes
and things to try.
Usually it took me only a few hours to code these;
Nebula was very well-structured and malleable.
I'd do another Nebula run, maybe do some debugging, then another run.

By the next meeting there would be more results to look at and discuss.
Some things worked and some things didn't.
We kept marching forward.
The algorithms kept improving.
We shifted from RFI removal to candidate finding.

At some point Eric realized that my initial code for generating
birdie spikes was unrealistically simple.
He made a long detour to get this right; it took about 6 months.
But this was critically important to getting valid results.

## Candidate scoring

## Debugging Nebula

I designed Nebula to be flexible and easy to debug.
It consists of a bunch of separate programs,
each which does something specific.
Two of these (RFI removal and candidate-finding in a pixel)
are pretty big; the rest are small.

But Nebula was still hard to debug.
This was partly due to the length of the debug cycle.
It might take several hours from making a change to seeing the results.
So my usual way of debugging - making guesses, trying stuff quickly -
didn't work well.
I needed to be more careful,
and spend more time staring at the code.

Another challenge was that C++ isn't memory-safe.
You can write buggy code that trashes your own data structures
or the malloc pool.
C++ won't give you compile-time error messages.
Your program will crash mysteriously, generally in a completely different
part of the code from where the bug is.

This happened to me a couple of time.
Something like taking the address of a local (stack) variable.
Tracking this down was extremely difficult;
Basically I turned off parts of Nebula until the crash disappeared;
each attempt took an hour or two.
Overall it took a couple of extremely stressful days.

In terms of programming language,
there was no viable alternative to C++.
These days I might learn Rust (which is memory safe) and use that instead.
Also, these days there are AI-based tools like Copilot
that are good at finding potential bugs.

## The Nebula pipeline


