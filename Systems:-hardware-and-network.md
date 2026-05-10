[Lebofsky]

Around that time our group occupied a small dusty room in the Space Sciences Laboratory. The Lab built a brand new second building across the parking lot. Our project was the first to move into the new structure and test out all the network/telephone wiring. To reward us for being witting guinea pigs we got our choice of a new much larger room to occupy, and thus snagged a huge space up on the third (top) floor. We enjoyed our new home - and the network links (10Mb) and phone lines worked perfectly. Given our good reviews, much larger groups then moved into the new building, horrified to discover that the one lab we took over was among the few that were wired properly. Most other rooms had mislabeled jacks and substandard ethernet cables. I guess we were lucky but still: ha ha!


[Lebofsky]

In January of 2002 the UC Berkeley campus maxed out its total bandwidth limit of 100 Mbits/sec. For perspective, many of y'all have similar bandwidth coming into your house these days. But back then this was a lot of bits. Still, the central campus networking group was slow to keep up with accelerating internet use and thus we hit this bottleneck much sooner than anticipated, and so every server at the university was choked and unable to send/receive packets through the traffic jam. As a result, the SETI@home project ground to a halt.

Of course this crisis brought into question an outdated UC policy. Up until then, for a tiny fee every month (something like ten bucks) you could get an IP address for a server, and connect it to the campus network with no limits on bandwidth usage. Our single SETI@home data server was transmitting data in both directions at 30 Mbits/sec on average, sometimes peaking up to 60.

So basically we were soaking up a third of the campus bandwidth, all for the same cost as somebody who wanted to plug their single Windows 98 desktop into an ethernet port. In fact, that one SETI@home data server handled more continuous network I/O than all the bits and bytes swirling around the ENTIRE INTERNET five years earlier.

However this log jam wasn't entirely our fault. Over Xmas break all the students discovered Kazaa, a functional replacement for Napster. When they returned from vacation the dorms became one giant Kazaa music piracy fest. Nobody saw this coming, and campus network engineers were caught unprepared for the sudden increase in usage.
 
But instead of combating illegal music downloads and pissing off students, it was much easier for the powers that be to force SETI@home off the network. It was a routing nightmare, but eventually we were able to install a commercial link for dedicated SETI@home use. It cost $1000/month for our own gigabit. Of course, none of the ancient network infrastructure coming out of our lab could handle that rate, so even though we were paying for a full gigabit, we were capped at 100 Mbit. At least we didn't have to share.

Campus eventually dragged their computing infrastructure into the modern age, but it took about 10 years of nagging and bureaucracy before they let us back on their network again. Nowadays I manage three dozen data servers at Berkeley for Breakthrough Listen, each with its own dedicated and ridiculously inexpensive 10 Gbit link to the world. Times certainly have changed.

[Lebofsky]

In the peak years of SETI@home all our servers were racked up in a nearby closet which we retrofitted with barely adequate air conditioning. Due to leaks the cooling system would slowly weaken over time and required occasional tune ups. So we set up various sensors and had a beeper that went off if the temperatures rose too high. The systems typically ran at 50 degrees Celsius. We'd get warnings if they shot above 60.
 
We'd trade off who had the beeper and thus who was responsible in case of crisis. I had possession of it one weekend afternoon when it started alerting with the message that temperatures were at 60. A minute later it beeped again. They were now at 62. Uh oh. This wasn't a slow leak, but something more like complete cooling system failure.

I shut down as many servers as I could remotely, but it was difficult to do them all or determine their current states (given slow network speeds and machines hanging on a nest of cross dependencies, plus we didn't have IPMI or web-enabled power strips back then). Anyway it would be much faster to deal with this in person and it usually took me under 15 minutes to get to the lab.

So I jumped in my car and sped off. Temperatures now at 64. Fearing typical weekend traffic on highway 24 I took surface streets, driving into Berkeley and up around campus. The path to the lab was a steep road that rises above the stadium. 

As I approached I discovered a college football game was happening at the moment. The traffic quickly worsened as football fans were struggling to park. I zig zagged in an angry panic around people and cars until I hit a road block.

I asked the campus policeman preventing my passage, "hey I work at the space lab - Can I get through?"

"Sorry," he said, "the road is closed during the game."

I pulled out my campus ID and explained this was an emergency, and again he simply apologized. The beeper warnings continued, now showing temperatures well above 70.

I yelled, "I have a million dollars worth of computer hardware melting right now! I need to get through!"

No dice. He wouldn't budge. He suggested I approach by way of the Claremont Hotel. Completely frustrated I swung the car around as swiftly as noisily as possible and screeched away. The detour added about 25 minutes to my journey - felt like an hour.

When I arrived at the lab I ran upstairs and threw the closet doors open. I was greeted with a chorus of beeps (the cries of servers in pain) and the smell of melting plastic. I quickly got the remaining computers powered off and left it that way for the rest of the weekend.

On Monday we got the air conditioning serviced and turned everything back on. We only lost a few hard drives (all safely in RAIDs), but otherwise no other obvious damage. Still.. thanks, college football.

[Lebofsky]

Unfortunately this was still early enough in the dot com days that a lot of the world, including all of UC Berkeley campus, didn't have any firewalls in place. Ridiculous but true! All of our servers were wide open to the entire internet, and we had to rely on the the resilience of the Solaris operating system to keep us and our data safe.

This was a nightmare as Solaris was pretty buggy and easily exploitable. I hate to complain as Sun was incredibly generous with us and donated most of the above equipment, but damn! The internet was much more like the Wild West back then. I miss those days as now the internet is big business built upon the worst anarchist, capitalist, and libertarian impulses, with all the lies that it works well, has a sustainable future in its current form, and is actually worth something. Anyway... we did our best to keep the hackers out, but we also had to trust all the other projects at the Space Sciences Laboratory - who shared our subnet - to do a comparable job.

A couple months into the project we were handling over a half million active participants. I was enjoying a day off hosting a July 4th barbecue at my house. But then I got a call from Ron, a wonderful guy who worked at the Exploratorium in SF and volunteered to write all the useful public-friendly copy on our web site. He asked if I put a picture of Alf the alien up on the SETI@home site. Umm.. no?! I ran to my computer, fired up the 56.6K modem, and then saw for myself that, sure enough, instead of our normal home page there was a Alf the puppet underneath the word "Wanted." NooooOOOOO!!

So I split the barbecue and sped up to the lab, rushed to Dan's desk and yanked the ethernet cord out of the wall. Pretty quickly I scanned the server and found not only a clue about the source of the intrusion (an undergrad's account password was stolen), but also that the hacker left instructions embedded in the HTML about how to revert the site back to normal. Thank you, I guess, you asshole.

Of course this made the news and was quite embarrassing. Even 20 years later you can google "SETI@home alf hack" and see lingering stories about it. For the record, the hacker got the password by first getting into a different project's login server and implanting a rogue ssh daemon which logged plain text passwords in a file. This student used that server as a gateway to get to our project, which is how his password got snagged.  

Well, live and learn. Most of our protection efforts up until then were focused on the download servers. We had all kinds of safeguards and mechanisms to prevent anybody from installing a fake SETI@home client - for example one that would wipe the user's computers clean or spread viruses - which could have been a real disaster. We even carried a beeper around to warn us immediately if checksums on any of the downloadable executables changed. So given our general lack of resources we were perhaps a bit stretched when it came to considering security for the scientifically non-critical and harmless web site, but not after that day!

The Space Lab did get a firewall shortly after that, in advance of the campus doing the same for the whole UC Berkeley network. And we migrated to linux once all the Sun machines died. The firewalls were immensely helpful, but as we were pushing out random astronomical data to millions of computers every day it was statistically likely that a string of numbers in our data would look like a bank account or social security # and thus all kinds of false positive alarms would go off. Ugh. We'd get panicked e-mails from users and have to put out several diplomatic fires.
