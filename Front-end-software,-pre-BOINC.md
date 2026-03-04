---
[DPA]

Note: by 'front end' I mean everything that produced
detections (spikes etc.):
data recorder, splitter, client, server, database.

## Client

In the original concept, the client was a screensaver.
It would start computing when the computer had been idle for some period,
and exit on mouse or keyboard input.
But I think it could configured to run all the time,
and the Unix versions could run in 'headless' mode, with no GUI.

Logically, the client had 4 functions:

* Connecting over the Internet to the server,
to upload result files and download workunits.
* Start and stop in response to user input.
* The graphics.
* Data analysis.

These were combined in a single program.

Eric wrote the data analysis code.
The initial version (I think) did all 15 DFT lengths,
and a small number of chirp rates.
It looked for 4 detection types: spike, Gaussian, pulse, triplet.
Autocorrs were added later.
It checkpointed at regular intervals (each DFT length?).

I wrote the networking code.
We decided early on to use HTTP (the Web protocol)
since some computers were behind firewalls that allowed only
outgoing HTTP and a few other protocols.
I wrote code to create HTTP headers; I don't think Curl existed yet.

I also wrote the graphics.
I wanted this to show an accurate picture of what the data analysis was doing.
So it showed a pseudo-3D picture of the power/freq/time arrays,
a graph that showed Gaussian and pulse fitting,
and textual information about the best detections found so far.

I had been watching Star Trek Next Generation,
and I copied the graphic design of the Enterprise bridge displays,
with rounded dividers and a purple-ish color scheme.

I developed the graphics on Windows, using a graphics library
(I forget which one)
that had MacOS and Unix/X11 versions.
This was my first experience with Windows, and Visual Studio.
It went pretty well; I like doing graphics programming.

On Win and Mac there was a lot of platform-specific stuff:
idle detection, fitting into the screensaver framework,
and installer logic.
To do these parts, we hired Charlie Fenton and Kyle Granger,
who were experts on Mac and Win respectively.
They were both great: I handed my code to them,
they went off and worked independently,
and in a month or so they had everything working,
not just on their computers but on the full range of volunteer machines.

## Server

At that point (1998) I was working at Tunes.com,
making a data-driven web site using C++, fast CGI, and Informix,
so we decided to use these for S@h.
Informix was commercial, but I guess they had a version
that was free for non-profit use.

I wrote a database schema with tables for things like user accounts,
computers, workunits, and results, as well as a C++ interface.
I wrote a 'scheduler' that communicated with clients,
and some C++ programs providing web interfaces for volunteers
and admins (us).
It was clunky but it worked.

When we launched in May 1999 we quickly ran into performance problems,
due to the scheduler's DB accesses.
Eric quickly modified the architecture so that a 'feeder' program
reads WUs from the DB (lots of them, in a single query)
and stores them in a shared-memory segment;
the scheduler maps this segment and gets WUs from it, no DB access needed.

In 2000 (?) we hired Eric Person to work on the web site and add some
community-oriented features like leaderboards and forums.
Eric preferred PHP to C++.
I quickly learned to love PHP and used it for all subsequent web stuff.

Also around that time Dan got his friend Ron Hipschmann
(who worked at the Exploratorium, developing science museum exhibits)
to make a set of web pages explaining the ideas behind radio SETI.

## ISME

Somewhat related to S@h:
I'd visited Arecibo a couple of times, and seen the little science museum there.
I got the idea for an interactive museum exhibit
illustrating radio SETI concepts in a game-like way.
I called this ISME (interactive SETI museum exhibit).

The idea: you see a star map with a couple hundred stars of various brightness.
Most of the stars produce pink noise (representing black-body radio emissions).
A few of them produce sine waves (narrow-band ET signals).
There's a fuzzy disk (the beam of a radio telescope)
that you can move around with the mouse or track ball.
You hear, through speakers, the sounds of the stars in the beam,
weighted appropriately.

The goal: find as many ET signals as you can in 1 minute.
It's sort of like a radio SETI sky survey.

I implemented this in HTML, Javascript, and Java,
which had the ability to create and play audio waveforms.

It all worked and (IMHO) was pretty cool, and educational.
I wanted to install it, kiosk-style, at Arecibo,
or the Exploratorium, or the Lawrence Hall of Science,
but this never happened.
I gave a demo for Jill Tarter at SSL;
she dismissed it, saying that the beam was too big or some other nonsense.

Web browsers no longer support Java so ISME doesn't work anymore.
It could be redone using HTML5 and Javascript.

---
