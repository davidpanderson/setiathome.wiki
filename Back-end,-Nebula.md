[DPA]
## Nebula origins

As of 2016, I needed money.
My NSF BOINC grant was running out.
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
The front end was still churning away, processing more data,
further enlarging the already-bloated Informix database.
But we had no back end, and no plans for how to make one.
NTPCkr wasn't the answer - it was too slow,
and we didn't know if its algorithms were correct.

For years, I'd been focused on BOINC and hadn't thought much about S@h.
When I finally did so, I was disturbed.
For years we'd been telling the ~1M volunteers that we were searching for ET.
They believed us, and they contributed in lots of ways:
running S@h, paying the higher electric bills,
developing GPU versions of the client, and many others.

But we weren't really doing SETI; we were just accumulating
a database of blips and beeps, probably all noise and RFI.
Maybe an ET signal was in there, but we had no way of finding it.

And we didn't tell anyone this.
We let people think that were patiently listening for ET,
when in fact we weren't really listening at all.
The more I ruminated on this, the more pissed off I got:
at the situation, at myself, at all of us.

I guess all this was understandable.
Keeping the front end going was a lot of work.
Everyone was busy; we were all working non-S@h stuff too.
There were no deadlines.
Time went by.
Donations kept dribbling in.
Inertia is a powerful thing.

An idea popped into my head: I'd develop a back end for S@h,
with a new architecture designed for flexibility and - above all - speed.
It seemed like we'd need some form of cloud computing to do this,
so I called it Nebula.

I approached Dan with this idea.
He - by tacit agreement of everyone - managed S@h's money.
We'd been accumulating donations in the SETI@home 'gift fund',
enough to pay me for a year or two.
Dan was immediately supportive of the idea.
I started drawing salary from the gift fund, and I got to work.

## Goals

A S@h back end would involve lots of algorithms.
In some cases - like frequency-zone RFI removal for spikes -
we had an idea of how to do it.
But for everything else, we were pioneering.
No one had done anything like S@h before,
with all the detection types, DFT lengths, chirp rates, etc.

In situations like this, you never get it right the first time.
You try something, run it, and look at the results.
They're not right.
So you change a parameter, or tweak the algorithm,
or throw it out and try something new.
This cycle might repeat scores or hundreds of times.
In some cases doing only a small part of the processing
reveals what's going on.
But in general you have to do the whole thing.

The length of the cycle is critical.
NTPCkr would have taken years to do a single run.
After a few cycles we'd all be dead.

So Nebula had an ambitious goal:
do the entire back-end processing in one day.
In the end, we almost achieved this; we got it down to about 2 days.
This was plenty fast enough to let us iterate on the algorithms many times.

## The Nebula blog

I decided early on to make the development of Nebula visible to the public.
So I maintained
[a blog, as a S@h message board](https://setiathome.berkeley.edu/forum_forum.php?id=1511).
Every few weeks, or whenever we'd made some progress, I'd write an article.
These were pretty technical; I didn't dumb down anything.
In part the blog was for my own benefit:
to organize my thoughts, and record the factors that went into our decisions.

A lot of S@h users read the blog; most of the entries had thousands of views.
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

I started with the NTPCkr code.
It had some pieces that might be useful:
Zone RFI removal and a bit of candidate-finding stuff.
I wanted to adapt this code rather then rewrite it.

Eric had developed a system that took an SQL schema
and auto-generated C++ code to parse DB rows into C++ objects,
and to convert these to and from XML.
He used this in NTPCkr.
I ran NTPCkr with a profiler and found that there was major overhead
related to nested C++ classes: lots of constructors and destructors.

The NTPCkr code was highly entangled.
Each C++ file included a 'master include file'
that included everything under the sun.
This meant that everything depended on everything else,
including (for example) Informix.

My plan was to make 'NTPCkr Lite',
which would produce the same results but would

* get its data from flat files rather than Informix (see below);
* use flat structs rather than nested classes;
* not use a master include file;
each C++ file included only the .h files that it actually needed.

I think this was a good approach.
It took me a couple of months to develop NTPCkr Lite,
and it was pretty hard; the NTPCkr code was big and complex,
and modifying it was like doing delicate brain surgery.
But in the end, I had a nucleus of code whose correctness I had confidence in,
and with the right architecture for moving forward.

## Data storage

At the start of S@h we had decided to stored detections (spikes etc.),
along with everything else, in the Informix DB.
This was, in retrospect, a mistake.
Managing the giant DB was a headache.
DB reads and writes were slow; that was the main bottleneck in NTPCkr.

So in Nebula, I decided to move all the data out of the DB and into
(Unix, flat) files.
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
a file sorted on some attribute,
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
* detection (spike, Gaussian, etc.)

Rows in a given table contains the ID of a row in the next table up.
To see if a result is redundant,
you'd need to fetch a workunit record, then a workunit group record,
then a tape record.
Each of these is a (slow) DB access.

Nebula eliminates these accesses.
A program 'digest' works from the top down, producing
binary files that map result ID to, for example, beam number.
Other programs (like RFI removal) memory-map these files,
and can find a detection's beam number with
(usually) a couple of memory references
and (occasionally) a single disk read.

## Back-end computing

Nebula was going to need lots of computing power and lots of storage.
Using volunteer computing wouldn't work - there was too much data,
and the turnaround time would be too long.

At first I looked at Amazon Web Services (AWS).
This cost money, but they gave academic projects a $5K credit.
There were two problems with AWS.
It was a pain in the ass to use.
Then Kevin Luoung, an undergrad who was helping me, hardwired our Amazon key
into some code, and checked it into the (public) git repo.
The next day our $5K credit was gone.

UC Berkeley had its own 'private' cloud.
I briefly looked at this, but it cost money too - even more than AWS.

I looked around some more.
There were clusters at other universities that
I could potentially use via Globus (Grid software).
UC had an IT office to help you do stuff like this.
I went there, and they tried to set up my Globus 'credentials'.
After an hour they hadn't succeeded;
Globus is an arcane, Kafka-esque quagmire.

I told all this to Bruce Allen;
he's the director of the Max Planck gravitational-physics institute in Hanover,
he created Einstein@home, and contributed a lot to BOINC.
Turns out he built a big (~4000 node) cluster called Atlas
at the Hanover institute.
He offered to let me use Atlas for Nebula,
on the condition that his name be on the resulting papers.
This solved all my problems.
Atlas was exactly what I needed for Nebula, and it was extremely easy to use.

For RFI removal I used a big 92-CPU machine with lots of RAM;
my program used all the CPUs.

Candidate-finding was the most compute-intensive step.
It involved a separate computation for each of the 16M pixels.
These took anywhere from a few seconds to a few minutes,
depending on how many detections were in the pixel disk.

I grouped pixels into jobs, and ran these on the cluster nodes
using [Condor](https://en.wikipedia.org/wiki/HTCondor).
I was amazed by how well Condor worked and how easy it was to use
(and dismayed by how difficult BOINC is, in comparison).

## R-trees

A common situation in Nebula: we have a large number N of detections -
a million or so.
We need to find subsets of these that lie in
particular ranges of time and frequency.
The size of a subset, M, is typically much smaller, like maybe 10.

To find a subset, we could scan through the entire set;
that would take O(N) time.
And we have to do this for each of the N detections.
That's O(N^2); too slow.

When I ran into this situation, I figured there must be an algorithm
that would find the subsets way faster, like O(M) rather than O(N).
And there was; it was called
[R-trees](https://en.wikipedia.org/wiki/R-tree).
There were a few implementations of R-trees.
I used the one from the [Boost library](https://www.boost.org/).

Making Nebula fast would have been impossible without R-trees,
and it would have taken me a long time to implement them myself.
So hats off to Boost.

However, there was (I think) a bug in the Boost implementation:
when the number of items in an R-tree exceeded some limit
(like 10 million), all of a sudden the performance plummeted.
I was able to work around this by, for example in RFI code,
dividing the detections by frequency
and using a few thousand (slightly overlapping) R-trees instead of one big one.

## The Nebula pipeline

A Nebula run consists of the following sequence of steps on Atlas:

* `digest`: flatten tape, WU group, and WU tables,
producing binary files indexed by result ID.
* `filter`: remove invalid and redundant detections.
* `get_pixels`: find set of pixels containing detections of each type.
* `pointing`: for each pixel, compute # of observations, and duration of
longest and 2nd-longest one.
* `birdie_digest`: create map from WU group to a result in that group.
(used by birdie_gen; spikes are added to that result).
* `birdie_gen`: create a set of birdies, and a corresponding set of spikes.
* `time_sort`: time-sort real spikes plus birdie spikes
* `time_index`: create time index
* `zone_finder`: find RFI zones; generate bitmaps per type and DFT length
* `remove_rfi`: remove RFI, creating .clean files
* `make_index`: time-index the clean files
* `pixel_sort`: create pixel-sorted detection files
* `pixel_index`: make pixel indices for these
* `pixels_bsort`: make a list of pixels with birdie pixels followed by random pixels
* `score_setup`: make 64-pixel 'jobs' for candidate finding
* `condor_submit`: run candidate finding using Condor
* `mp_unique`: prune overlapping candidates; keep larger one
* `score_finish`: concatenate candidate lists

Then, on the UC Berkeley server:

* `get_atlas_data`: copy Atlas files: birdie info, pointing, detections, zones.
* `score_analyze`: normalize score factors; generate ranked candidate lists;
analyze birdie rankings; generate plots
* `sensitivity`: make graphs of % of birdies discovered as a function of power

Each step takes in some files and produces other files.
There are a lot of these files.
To keep them straight in my own head,
I made [a list of them](https://setiathome.berkeley.edu/nebula/files.php).

Unix has a tool called `make` for situations like this.
You can create a 'Makefile' saying which files depend on which others,
and how to create each file from the ones it depends on.
When you run `make`, it looks at the modified times of all the files,
and runs those steps whose inputs are newer than its outputs.

I made a Makefile describing the Nebula pipeline.
That made it easy, for example, to run steps one at a time,
not leave out anything by mistake,
and not do any redundant computation.

## Debugging Nebula

I designed Nebula to be flexible and easy to debug.
It consists of a bunch of separate programs,
each of which does something specific (see above).
Two of these programs (RFI removal and candidate-finding in a pixel)
are pretty big; the rest are small.

But Nebula was still hard to debug.
This was partly due to the length of the debug cycle.
It could take several hours from making a change to seeing the results.
So my usual way of debugging - making guesses, trying stuff quickly -
didn't work well.
I needed to be more careful, and spend more time staring at the code.

Sometimes - like when using Condor - it wasn't feasible
to use a debugger like gdb.
And sometimes the bug mysteriously disappeared under gdb.
I did a lot of printf() debugging.

Another challenge was that C++ isn't memory-safe.
You can write buggy code that trashes the malloc pool,
or your own data structures,
and C++ won't notice this at compile time.
Your program will crash mysteriously, generally in a completely different
part of the code from where the bug is.

This happened to me a couple of times.
Something like taking the address of a local (stack) variable.
Tracking this down was extremely difficult;
Basically I turned off parts of Nebula until the crash disappeared;
each attempt took an hour or two.
Overall it took a couple of extremely stressful days to find the bug.

In terms of programming language, there was no viable alternative to C++.
These days I might learn Rust (which is memory safe) and use that instead.
Also, these days there are AI-based tools like Copilot
that are good at finding potential bugs.


## Birdies

The S@h back end had two main tasks:

* Identify and remove RFI (detections with terrestrial, human-made sources).
* From the clean detections, identify and rank 'signal candidates'.

We had a vague idea of algorithms to do each of these,
but we had no way to evaluate the algorithms,
so we didn't know how well they worked, or how to improve them.

For example, the RFI algorithms should remove RFI.
But equally importantly, they should NOT remove
things that are not RFI - like ET signals.
How could we check this, without having any actual ET signals?

There was a similar problem with candidate-finding.
We wanted to find - and give high ranks to - ET signals,
which might be barely above the noise floor,
and might wobble around in frequency due to Doppler drift.
How could we verify that our algorithms actually did this?

I proposed an approach that would let us do both things:
create artificial ET signals, or 'birdies'.
This is a common technique in signal-analysis systems:
inject a simple signal (like a sine wave) and make sure
the systems detects it, at the right frequency.

We could have added birdies in our time-domain data,
but this would have been hard;
ET signals would not be sine waves.
They'd vary in frequency in complex ways,
and they'd get louder and softer as the beams passes over them.
And we'd have to run the data through the splitter and the client.

Instead, we injected birdies at a higher level.
I wrote a program that took a birdie
(described by its sky position, power, bandwidth,
and the orbital/rotational parameters of its transmitter),
found the time periods when one of the Arecibo beams was pointing
near the position, and generated a list of spikes
that would have resulted from the birdie signal.
(We only did this for spikes; we could have modeled pulsing signals etc.
but we didn't get around to it).

My program was overly simplistic.
Eric wrote a much more accurate (and complex) version
that modeled in detail how the client worked, and lots of other factors.
This was a big job; it took him several months.
But I think it was crucial to get it right.

We could generate thousands of birdies,
covering the entire space of plausible signal parameters.
This finally gave us a tool for evaluating and improving algorithms:

* We could look at birdie spikes were flagged as RFI,
and adjust the algorithms to reduce this to expected levels.
* We could look at the signal candidates resulting from birdies,
and adjust the algorithms to detect more of them and rank them higher.

In addition, birdies let us estimate the
'candidate sensitivity' of our entire system (see below).

## Visualizations

It was clear that we needed visualizations
of both the inputs and outputs of our algorithms.

The main visualization was the waterfall plot,
which shows the detections (color-coded by type)
in a given time/frequency rectangle,
and lets you zoom or translate in either dimension.
It was also important to show beam motion during the interval;
we came up with a way of showing this with another plot on the side.
Waterfall plots were our basic tool for understanding RFI.
I wrote this in PHP, using gnuplot to make the graphs.

I created other visualizations that showed the sky positions
of detections in a signal disk,
the distribution of signals over time,
and various other things.
I implemented whatever Dan or Eric wanted.
With the sorted/indexed data storage, it was all pretty easy.

## A Golden Era of productivity

By 2018, the basic parts of Nebula were working.
I could do a Nebula run on Atlas and ship the results
(e.g. the RFI-cleaned detections, and the candidates) back to UCB,
all in a day or two.
Eric and Dan could look at the waterfall plots and evaluate the results,
e.g. find RFI that our algorithms had missed.

This enabled a period of consistent progress.
We had a weekly meeting in Campbell Hall - Tuesdays at 2? I forget.
There was a big computer screen for looking at graphs and web pages,
and a white board for drawing diagrams.

For the first time in a while, we were making real progress.
There was brainstorming.
Everyone got involved.
It was fun; I had a blast.

Each meeting produced a list of changes and things to try.
Usually it took me only a few hours to code these;
Nebula was well-structured and malleable.
I'd do a Nebula run;
sometimes I'd need to do some debugging, then another run.

By the next meeting there would be more results to look at and discuss.
Some things worked, others didn't.
We kept marching forward.
The algorithms kept improving.
We gradually shifted from RFI removal to candidate finding and scoring.

## Candidate scoring

A signal candidate (or 'multiplet', as we called them) is
a set of detections that plausibly come from the same (cosmic) source.
That means that their sky positions are close (i.e. within a beam width)
and their frequencies are either close (for barycentric candidates)
or are close locally and don't change too fast globally
(non-barycentric).

Nebula could find millions of candidates; noise produces them.
The hard part was figuring out which ones might be an ET signal.

The overall plan was:
Nebula would generate some kind of ranked list of candidates.
Human experts (namely Dan and Eric) would manually examine these:
e.g. looking at the waterfall plots of their detections,
and discarding those that were actually
RFI that had slipped through our filters.
The candidates that passed this inspection would then be
re-observed using a better telescope (namely FAST).

It would take a few minutes to inspect each candidate,
and Dan and Eric had only so many hours in a day.
However we ranked the candidates, we'd only have time
to inspect the top 1000 or two.
So the way we ranked candidates was critically important:
if an ET signal produced a candidate, but it was outside
the top 1000, we'd never look at it.

Eric defined and quantified three 'score factors' for candidates;
attributes that we'd expect ET signals to produce.

* Power factor: the mean power (as a multiple of the noise floor) of the detections.
* Time factor: do the time intervals of the detections
mostly cover the time that we observed the pixel?
* Density factor: how closely grouped in position and frequency
are the detections?

Each of these is computed as a probability:
the likelihood that a candidate with those attributes would arise from noise.
We converted each probability to a 'score' (bigger is better)
by taking the log and negating.

It seemed reasonable to combine these into an overall score
by multiplying the probabilities (i.e. adding the scores).
But when we looked at the results (the top-ranking
thousand or so candidates), there were two problems:

* Because of the distribution of scores,
one of factors (I forget which) dominated.
* There were no birdie multiplets in the top 1000.

I figured there must we a way to weight the score factors
that would capture the true merit of a candidate,
and would rank birdie candidates higher.
I wrote code that used nonlinear optimization to find the optimal weights.
A Chinese postdoc (I forget his name) tried using machine learning for this.

This turned out to be a rabbit hole.
Given a set of birdies, my algorithm could find weights
that ranked them highly.
But other birdies would then be ranked even lower than before.
The ML approach didn't work either.

In the end I discarded this approach and did something simpler:

* Normalize each score factor so they all have the same
25th and 75th percentile.
* Look at 7 different 'score variants':
each factor separately, each sum of 2 factors,
and the sum of all 3 factors.

Instead of giving us a single ranked list of candidates,
this gave us 7 ranked lists, one per variant.
We'd manually look at, say, the top 100 in each list.
We'd consider a birdie candidate to be 'discovered' if
it appeared in any of these lists.

This worked.
Birdie candidates routinely appeared in one of the top-100 lists.
And the higher the birdie power,
the higher the candidate was typically ranked.

## Estimating sensitivity

In noisy situations like radio SETI,
the idea of 'sensitivity' is: for a given probability threshold X,
what is the signal power P above which you'll detect the signal
with probability > X.

Radio SETI projects typically report what I call 'detection sensitivity':
the power above which their instrument outputs a 'hit' of some sort.
Detection sensitivity can be computed from the background noise from space,
the thermal noise from the instrument, the area of the telescope,
and a few other factors.

But if we think of a radio SETI project as a whole,
including RFI removal and some form of candidate-finding
that generates a list that humans inspect,
this is not a meaningful measure of sensitivity.
If you're in a noisy RFI environment, or your RFI algorithms
are too aggressive,
your hardware can detect a hit but it will get discarded.
Or it won't make it into a high-ranked candidate.

So, from the viewpoint of finding ET,
what really matters is what I call 'candidate sensitivity':
the power above which a signal makes it through RFI removal
and into a candidate that humans inspect.

Using birdies, we were able to estimate the candidate sensivity of S@h.
We generated lots of birdies, with a range of powers,
and ran the resulting spikes through Nebula, together with the actual spikes.
For each birdie, we checked whether it produced a candidate
that was 'discovered' - i.e.
that appeared in the top-100 list for some scoring variant.
We then found the power above which > 80% of birdies were discovered.

Candidate sensitivity depended on

* The bandwidth of the signal; we looked at 15 ranges,
corresponding roughly to the DFT lengths.
* Whether the signal was bary or non-bary.

For a particular bandwidth, we generated birdies only in pixels that we'd
observed for long enough intervals.
For the narrowest bandwidth (0.07 Hz), the DFT bins are 13s long,
so we need a 26s observation to be sure that the bin
is entirely within the observation.
We had such observations in only 3% of the sky.
So for narrow bandwidths,
we had good candidate sensitivity but only in a small part of the sky.

## Nebula and SERENDIP

SERENDIP is a digital spectrometer situated at the telescope.
SERENDIP has been around for decades, and the hardware has
gone through several generations (SERENDIP 1, 2, ...).
These had been deployed at various telescopes
(Arecibo, Parkes, Green Bank, FAST).
The current version does DFTs with a fixed resolution (about 1 Hz) in real time,
and outputs 'hits' with power above a noise floor.
It does the same thing as the entire S@h front end, except:

* More limited: 1 detection type (spike), 1 DFT length, no coherent integration.
* Wider bandwidth: several 100 MHz rather than S@h's 2.5 MHz.

A rudimentary back end for SERENDIP had been developed:
it did RFI using only a zone algorithm,
and candidate finding by looked for strong hits
(but not repeated hits at the same position and frequency).

Dan observed that Nebula did some things that SERENDIP lacked.
So I spent some time modifying Nebula so that it would work with
SERENDIP data too.
This involved small but widespread changes; the pipeline was shorter.
SERENDIP's larger bandwidth exposed the R-tree problem mentioned above;
I worked around this by dividing the data into frequency bands
and processing them separately.

There were SERENDIP-based projects in China and Italy,
and I helped them set up Nebula.
But I don't think either group had the technical resources to
follow through and get results.
