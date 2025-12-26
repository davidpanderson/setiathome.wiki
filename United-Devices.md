In early 2000 S@h had a problem:
because the client was monolithic,
each time we wanted to change the data analysis code
we needed to release a new version,
and volunteers had to download and install it.

Did we force them to do so by not accepting results from old clients?
I don't remember.
But each time we released a new version we lost a fraction of volunteers.

Anyway, we needed a client that could automatically download
new versions of the science logic;
this was going to be a lot of work.

I had another problem: Tunes.com had folded,
and I was out of a job.

A potential solution to both problems emerged.
Three guys with corporate managerial experience (Dell, Intel)
approached me; they were creating a startup company
to build a volunteer computing infrastructure, and monetize it.
They wanted me to be the CTO.
They would let S@h use it for free
(the details were unclear; e.g. would we give them our user email addresses?).

I had misgivings; to be brutally honest, the guys were not real sharp.
But I agreed to work for them.
They called the company 'Ethergent' (a bad name)
and later changed it to 'United Devices' (also bad).

I pitched the idea to the S@h guys (Dan, Eric, Jeff, Matt).
They had misgivings too, but agreed to give it a try.

They managed to get some meetings with Sand Hill VC firms.
I attended these and was a bit embarrassed.
No one bit.
They gave up on the idea of locating the company in Silicon Valley
and rented office space in Austin TX.
The idea was that I would work there one or two weeks per month.
They rented a nice apartment for me and equipped it with a grand piano.

I wrote a basic volunteer computing infrastructure for them.
It borrowed some ideas from S@h, like the shared-memory job buffer.
But it was more general:

* It could dynamically download programs.
* It used XML for storing status and configuration.
* Jobs could have multiple input and output files.

At some point I got tired of commuting to Austin.
I persuaded them to rent office space in Berkeley.
They had hired a smart software guy named Justin Lee,
who I liked a lot, and he wanted to move to the Bay Area.
He did.
They also briefly hired Rob Vaterlaus.

That went on for a couple of months.
Then they hired several guys from Distributed.net
(another early volunteer computing project)
to work in the Austin office.

Predictably, a rift developed between the Austin and Berkeley development groups.
In fact there was never any communication at all, not even a meeting.
The Austin guys thought my coding style was archaic
(e.g. using printf() instead of << iostream <<).
They wrote a new system, starting from scratch.

When I learned of this, I didn't care;
I'd pretty much written off United Devices.
We closed the Berkeley office.
Justin Lee enrolled in law school at Berkeley.
I switched to an Advisor role, at reduced salary.
I started to work on BOINC,
making sure to not look at any United Devices code in the process.

But that wasn't the end of it.
In March 2002 I was working in 325 SSL,
and some kind of cop came in, dropped a thick pile of papers on my desk,
and said I was being sued by United Devices and needed to stop working on BOINC immediately!

Of course this was a shock, but I felt better after looking at the papers.
They asserted that I had stolen UD's 'trade secrets' and used them in BOINC.
But the 'trade secrets' were all bogus.
For example, the first one was 'an interface to shared memory offering
open, close, attach, and detach operations'
(this is not a trade secret: EVERY such interface has these operations).
Some of the 'trade secrets' were things we had invented for S@h, before UD existed.

I called up the UC System legal department and described the situation to them.