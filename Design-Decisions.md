This is just some scratch space to write out some decisions, and possibly change them.

# Locking and Concurrency

This is quite possibly a bad idea, but the goal is to have the event loop

    epoll device node -> read node -> dispatch to translator -> write to virtual slot

be lock-free to avoid input latency. I have done no testing to see how much slow down introducing locks might bring, and so this might be a disaster without a good reason. It seems to be working fine though, as `write` calls are atomic. If you have some testing that even under a reasonable load the input delay is minor, we could save some headaches here.

It will be easier to transition from attempted lock-free to lock-ful than vice versa.

All other behavior is not latency critical, and should be appropriately synchronized. This includes adding/removing devices, changing profiles, parsing, and printing.

# Event Translator Cloning

Event translators are stored in profiles and such as objects able to clone themselves. I wasn't sure how else to handle this, as I didn't want device threads to handle parsing yet again. They aren't simply lambdas as some translators really could use the nice state keeping of having a true class.

The main fallout of this decision I see is that there is a hard constraint that two events of different types (ABS vs. KEY vs. REL) cannot have the same name, as they'd have to somehow share a translator.

With the addition of optional parameters, the effort of parsing in every device thread is likely worth it now. A future version will transition profiles to storing just strings in the future.