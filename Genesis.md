## The idea

[Anderson]

I was on the faculty of the UC Berkeley Computer Science Dept.
from 1985 to 1992.
I was interested in operating systems and software in general.
Back then people were excited about 'shared-memory multiprocessors' -
computers with more than one CPU
(these days, of course, all computers have many CPUs).

The Internet was getting started around then.
It let any computer communicate with any other computer.
It seemed to me that if you need computing power,
instead of putting a few CPUs in a box
it would make more sense to aggregate much larger numbers of computers
using the Internet.
In c. 1988 I developed a system -
[Marionette](https://continuum-hypothesis.com/papers/ADA620734.pdf) -
that did this, but only on Unix systems.

David Gedye, from Australia, was a graduate student in the department.
He TA'd in a class I taught, and we became friends.
He got his Masters, and eventually
moved to Seattle and worked for a Paul Allen startup called
[Starwave](https://en.wikipedia.org/wiki/Starwave).

In January 1995 he called me, very excited,
with an idea so big it he wanted to convey it in person.
So he flew down to Berkeley and we went for a hike.

[Gedye]

The idea kicked off after ruminating about the moon landing,
which had had its 25th anniversary the year before.
I was just old enough to remember as an 8-year-old having a sense that everyone around the world was paying attention and rooting for those three astronauts in their flimsy capsule.
The moon landing was truly a species-unifying event, and I wondered whether we would ever see another like it.
Thoughts like this naturally lead one to SETI,
and because I had recently been working on an online product where home computers connected over dial-up to network servers,
I wondered whether there could be any way for home computers to be involved in SETI.
Even then, I imagined a geeky screensaver,
where people could proudly show others that they were helping to look for aliens.
Who wouldn't want to put their spare computer time to that?

[Anderson]

Dave Gedye had come up with the name 'SETI@home' for the project.
There were some misgivings about this -
I think there was a tech company called '@Home' -
but we couldn't think of anything better, so it stuck.

Dave and I realized that this way of computing might
be useful not just in SETI but in many science areas -
anything involving lots of independent jobs
whose memory and disk space requirements would fit on an average home computer.
We envisioned an organization called 'Big Science' that would do this.
I sketched an architecture (whose details I forget) on some big pieces of paper.
We registered the domain name 'bigscience.com' for a year.
But we didn't pursue this.

## Feasibility study

[Gedye]

But would it be scientifically legitimate?
It seemed unlikely.
With download speeds as they were (about 3kB/s on a 28.8 "fast" modem),
getting even 1MB of data down to each PC would have required 5-8 minutes of dedicated modem time on connections that were often intermittent.
So, could any legitimate SETI science be done on even smaller slices of data?
For that question, I went to the radio SETI expert at the University of Washington,
[Woody Sullivan](https://en.wikipedia.org/wiki/Woodruff_T._Sullivan_III).
Woody was the ideal first collaborator on this idea:
he did some back of the envelope calculations and concluded that yes,
as little as 1/4 MB of radio telescope data could be profitably analyzed
to find signs of radio frequency transmissions originating outside the earth.
Many details would have to be worked out,
but this was the kind of project that could get some real science done.
And according to Woody,
[Dan Werthimer](https://en.wikipedia.org/wiki/Dan_Werthimer),
at the UC Berkeley Space Sciences Lab (SSL) was the guy to talk to about this.

[Anderson]

During the rest of 1995 we had several meetings in Berkeley
to discuss the viability and technical details of SETI@home.
I think Woody joined us for a couple of them.

At that time, a typical home computer ran Windows,
had a Pentium processor that did a few MFLOPS,
had about 16MB of RAM, had a few 100MB of disk space,
and was connected (sporadically) to the Internet
by a 28.8kbit/sec modem connection.
We needed to design things so that a job
would involve no more than a few minutes of network usage
(file download and upload)
and would finish in a reasonable amount of time - a day or so.
Jobs would also have to fit in memory and on disk.

Given these constraints, we had to figure out if the project made sense -
i.e. if we could accomplish scientific goals that
weren't feasible with existing technology such as SERENDIP.
We had no interest in doing some kind of PR gimmick.

The first decision was to limit our frequency coverage
to a 2.5MHz band centered at the 1.42 GHz hydrogen line.
This would be wide enough to include any plausible Doppler shift
(due to rotation/orbit motions of the transmitter and receiver)
assuming ET was transmitting around 1.42 GHz.

We'd sample this band with 1-bit resolution.
Then we'd divide the data in two dimensions: frequency and time.
We'd divide it into overlapping 107-second intervals
(long enough to include the features of interest)
and we'd split the 2.5MHz band into 256 10KHz sub-bands
(wide enough to handle most Doppler drift over 107 seconds).
The resulting data chunks - we called them 'workunits' - were about 350KB.
It would take less than a minute to download at 64Kb/sec.

We discussed how we'd analyze this data in the
client (the screensaver program).
The first idea was to use a lot of frequency resolutions (DFT lengths)
ranging from 1221 Hz down to 0.07 Hz.
Compared to instruments like SERENDIP -
with a single resolution, typically around 1 Hz -
this would give up better sensitivity both
to long narrowband signals and to short pulses.

We did a crude calculation of how long this analysis would take on a Pentium,
and the results were encouraging: it would take a few hours,
and if we got 50,000 volunteers running the program full time,
we'd be able to keep up with the data stream
if we recorded full time at Arecibo.

The bottom line: with reasonable assumptions,
we'd be able to make a scientific contribution.
So we decided to move forward with the project.


## The team

[Anderson]

Having decided that the idea was feasible,
we started to think about who would actually carry it out.
At that point (1996 or so) I was working at a doomed startup (Tunes.com)
and had some free time, so I signed up.

Dan had been doing radio SETI for many years.
He designs analog and digital electronics,
and had built a series of instruments -
[SERENDIP 1, 2, etc.](https://en.wikipedia.org/wiki/SERENDIP) -
that compute the frequency spectrum of radio waves,
in real time, at the telescope.
He had installed SERENDIP at the
[Arecibo radio telescope](https://en.wikipedia.org/wiki/Arecibo_Telescope),
operating 'commensally':
other astronomy projects controlled the pointing of the telescope,
but his instruments operated continuously,
analyzing data from a 'beam' (the small disk that the telescope sees)
that moves unpredictably over the sky.
The result was a sort of 'sky survey': over time,
the beam covered almost the entire sky visible to the telescope.

So Dan was a key asset: he could build
the electronics for recording data in the form we'd need,
and with his help we could operate this at Arecibo,
which at that time was the world's largest radio telescope.

We knew that SETI@home would require lots of computing
power and storage on the server side.
We'd need people to assemble and maintain the server.
Fortunately, there were two excellent people already at SSL:
Matt Lebofsky and Jeff Cobb.
They're both world-class system/network/DB administrators,
and also with programming skills (Matt is a big Perl fan,
Jeff wrote FORTRAN for railroad companies in an earlier job).
They'd both worked with Dan on SERENDIP.

At some point,
[Eric Korpela](https://en.wikipedia.org/wiki/Eric_Korpela) -
an astrophysicist at SSL,
and an expert in statistics and signal processing -
joined the project.

So we had a core team, and remarkably this team
worked together for over 20 years.
We all had some free time to work on SETI@home.
But almost all home computers ran Windows or Macintosh,
and none of us had much experience developing on these platforms.
We'd need to hire a couple of people.
And that would take money.
