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

# Old cruft that should be removed

These are obsolete decisions, still hanging in the code at the time of writing, but removing them is lower priority than feature fixes at the moment. This section is just an apology to whoever jumps on and wishes to contribute. These decisions have no justification.

- The categories for event descriptions in `list_events`
- The `name_info` returned by `list_devices`. Should change to some generic device iterator. (probably a functional argument that the driver handles iterating over.
- Various functions written alone as a prototyping phase and should be gathered into a class.
- The `event_translator` classes should be split up into files.
- The use of `char *` instead to `std::string` in a lot of places. Most of these are not time critical, and the latter is likely more convenient.