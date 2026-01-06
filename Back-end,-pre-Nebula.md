[ML - a bit sloppy thus far and much help still needed on the details]

SETI@home generated many potential signals, but we still needed human eyes/brains to help quantify the "goodness" of each. Eric led the charge coming up with a scoring mechanism, which was the probability we'd see a signal of that type and that power in random noise. The lower the score, the lower the probability, and thus the more interesting.

## NTPCkr

Given we had billions of signals, we needed to automate this process as much as possible. As well, inspired by the success of Stardust@home which had volunteers looking at images on line and "voting" on scientific interest, we designed the NTPCKR or "Near Time Persistency Checker." "Near Time" because we hoped to be able to add new signals to the queue and process them close to real time, and "Persistency" because the more persistent a signal over multiple observations, the more likely it wasn't random. 

We scored all the signals already in the database, and then would score any signal coming in. We had the sky divided into pixels (using a variant of HEALPix) and would multiply the scores of any signals in that pixel, resulting in even lower probabilities, and then sort all pixels by score. 

Jeff and Matt built the database and web framework so that the "best" pixels and their constituent signals were presented to volunteers via the web. The volunteers could view these signals as a waterfall plot (frequency vs. time) which would make immediately clear to human eyes if this was an intriguing signal, or an edge effect, or (most likely) RFI, and then vote on its quality. A separate forum group was established for volunteers to discuss anything they found if they felt other opinions were necessary. If a signal was voted to be of human origin or an instrumental artifact, the signal was tagged as such, and then the pixel score adjusted, thus causing it to immediately drop down the list, and then more exciting pixels would bubble to the top and get the next bit of volunteer attention. Ultimately, we should be left with only the best pixels, right?

Outside of the science, another motivating factor to push this project forward was the SETI@home Ten Year Anniversary celebration, which included planned talks by Jeff and Matt describing the NTPCkr. They succeeded in having a working prototype by then. 

However, during this push it became clear that, while engaging the public in a positive new way, having human them sift through billions of signals that were mostly (frankly, all) RFI would be boring and disappointing. Even still, it would take forever before the truly good pixels became obvious. The team continued to finish the work, but this didn't end up having much utility.

Many SETI Institute scientists were the Ten Year Anniversary celebration, and they were inspired to try this themselves. After much effort and promotion they, too, learned the cons unweighed the pros. 

[ insert comment here about being too ahead of the curve on "labeled data" ] 