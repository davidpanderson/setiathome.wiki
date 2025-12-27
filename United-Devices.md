[DPA]
In early 2000 S@h had a problem: the client was monolithic,
so each time we wanted to change the data analysis code
we had to release a new client version,
and volunteers had to manually download and install it.

Did we force them to do so by not accepting results from old clients?
I don't remember.
But each time we released a new version we lost a fraction of volunteers.

Thus we wanted to change the client so that it could automatically download
new versions of the science logic, with no user involvement.
This was going to be a lot of work.

I had another problem: the company I had worked for (Tunes.com) folded,
and I was out of a job.

A potential solution to both problems popped up.
Three guys approached me; they were doing a startup company
to build a volunteer computing infrastructure, and monetize it.
The guys (Ed Hubbard, Lance Hay, Jikku Venkat)
had corporate managerial experience at Dell and Intel.
They wanted me to be CTO.
They would let S@h use their infrastructure for free
(the details were unclear; e.g. would we give them our user email addresses?).

I had misgivings; to be brutally honest,
the guys were not the sharpest I had ever met.
But I agreed to work for them.
They called the company 'Ethergent' (a bad name)
and later changed it to 'United Devices', or UD (also bad).

I pitched the idea to the S@h guys (Dan, Eric, Jeff, Matt).
They had misgivings too, but agreed to give it a try.

UD managed to get some meetings with Sand Hill VC firms.
I attended these, and was a bit embarrassed.
No one bit.
UD gave up on the idea of locating the company in Silicon Valley
and rented office space in Austin TX.
The idea was that I would work there one or two weeks per month.
They rented a nice apartment for me and equipped it with a grand piano.

I wrote a basic volunteer computing infrastructure for UD.
It borrowed some ideas from S@h, like the shared-memory job buffer.
But it was more general:

* It could dynamically download programs.
* Jobs could have multiple input and output files.
* It used XML for storing status and configuration.

UD was often a comedy of errors.
Their CFO, Lance Hay, decided that their 'data center'
needed a backup power supply.
So he bought, on eBay, a gigantic diesel generator,
resembling an engine from the Titanic.
He had it shipped from Arizona to Austin.
It sat outside and wouldn't start.

At some point I got tired of commuting to Austin.
I persuaded UD to rent office space in Berkeley.
They had hired a smart software guy named Justin Lee,
who I liked a lot, and he wanted to move to the Bay Area.
He did.
They also briefly hired Rob Vaterlaus.

This arrangement lasted for a few months.
Then UD hired several guys from Distributed.net
(another early volunteer computing project)
to work in the Austin office.

Predictably, a rift developed between the Austin
and Berkeley development groups.
In fact there was never any communication at all, not even a meeting.
The guys in Austin thought my coding style was archaic
(e.g. using printf() instead of << iostream <<).
They wrote a new system, starting from scratch.
My code was discarded.

When I learned of this, I didn't care;
I'd pretty much written off UD.
We closed the Berkeley office.
Justin Lee enrolled in law school at Berkeley.
I switched to an 'advisor' role at UD, at reduced salary.
I started to work on BOINC,
making sure to not look at any UD code in the process.
Eventually I quit altogether.

But that wasn't the end of it.
In March 2002 I was working in 325 SSL,
and a cop came in, dropped a thick pile of papers on my desk,
and said I was being sued by UD and needed to stop working on BOINC immediately!

Of course this was a shock, but I felt better after looking at the papers.
They asserted that I had stolen UD's 'trade secrets' and used them in BOINC.
But the 'trade secrets' were all ludicrously bogus.
For example, the first one was 'an interface to shared memory offering
open, close, attach, and detach operations'
(this is not a trade secret: EVERY such interface has these operations).
Some of the alleged 'trade secrets' were things we had invented for S@h,
before UD existed.

I called up the UC System legal department and described the situation to them.
They were extremely helpful.
I had several conversations with their head lawyer,
who took a personal interest in the case.

We arranged a meeting at the UC headquarters in Oakland.
UD's lawyer and a couple of technical guys came out.
I had prepared.
I started the meeting with presentation that destroyed
every single one of their claims.

Their lawyer requested a break so they could confer in private.
They came back with tails between legs.
They'd drop the lawsuit,
and pay $10K they had promised to S@h,
if I would get rid of some minor DB interface code from BOINC -
something I'd planned to do anyway.

I accepted this deal, and took the opportunity to
briefly admonish my former co-workers for taking part in
something they knew was fraudulent.

UD somehow survived for a few years.
As [grid.org](https://en.wikipedia.org/wiki/Grid.org),
they operated a volunteer computing project,
including something called 'Patriot Grid' that ostensibly
fought 'biological terrorism'.
They eventually (2007) got acquired by Univa,
a company trying to commercialize Grid software like Globus.

Years later I ran into the UD CEO, Ed Hubbard, in an airport.
He was genial, and said the lawsuit was 'just business'.
Curious logic: it cost them a lot of time and maybe $100K,
and it had no chance of accomplishing anything.
