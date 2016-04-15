This page is just a scratch space with some musings for further development. Comments are welcome. The author is a busy grad student, and this project is likely to stall for extended periods. If you wish to contribute, feel free to tackle any of these.

# Mouse emulation

Two uinput mouse devices will be created, one each for absolute and relative events. Both will be placed under the keyboard output slot for convenience, events can be distributed to the appropriate device based on EV_ABS vs EV_REL.

Some extra event translators will need to be written, and added to the appropriate automagic selection based on event type.
- `btn2rel` When the button is held, `EV_REL` events should be generated at a consistent rate and direction.
- `axis2rel` When the axis is outside a deadzone, `EV_REL` events should be made at a consistent rate and direction.
- `rel2rel` Possibly do some multiplicative scaling.
- `rel2axis` and `rel2btn`: Not really sure what the desired behavior here should be.

The first two will likely need the event translator to maintain it's own thread for events, at least as a first early implementation. A better implementation might involve each device/output slot maintaining a single thread for all such repeating events, and having the event translator just post values to that thread.

In the distant future, one might look into specialized translators for making mouse movements an FPS might expect.

# Profile folders

Allow the user to specify a folder in which to load all profiles. This would allow for splitting the profiles for various drivers into separate files. 

Some sort of precedence would be needed, as some drivers might want to inherit events and only specify minor tweaks. 
- Number the files to ensure their ordering?
- Require some sort of manifest file in the folder?

# Profile DAG

Let a profile declare a parent/subscribe to changes. This behavior is already emulated in the driver/device profiles. This would be most useful in having a root `gamepad` profile, allowing a profile file to just declare what gamepad events mean, followed by the few overrides required by specific devices.

For example, when playing an retro game with a gamecube controller, it has no select button, but mostly matches a standard gamepad. One would declare all game pad events, and then add an extra line saying the gamecube Z button acts as select.

What should be done if a user tries to make a cycle in this DAG?

# Slots on Demand

Currently all virtual devices are created on start-up, and can be neither created nor destroyed. One might want to create virtual devices only when input sources are connected or in use.

Due to keeping concurrency simple, this will likely be implemented by having the number of `output_slot`s be fixed during runtime, but allow for an `output_slot` to create/destroy its uinput device as needed. This puts an  upper limit on how many might be in use at one time. (Growing the `output_slot` should be fine, it is freeing them that is a problem.)

The main issue here is player numbering, once that support is in place. Most games will number controllers based solely on their node names, which come from the order they are created. Creation and destruction of event devices can destroy this ordering.

In particular, if virtual devices are created only after an input source requests it, this means the original input device will always have precedence over its virtual replacement!

I consider the ability to let multiple input devices end up on the same slot as a critical feature and design goal of MG. This complicated slot allocation is not an incidental feature.

# Virtual Pad Styles

Related to the above, it would be nice to create a library of virtual uinput device specifications, allowing an `output_slot` to change the virtual device it presents.

Any run time changes run into the same creation/destruction ordering problems.

Combining this with `gendevice` files, MoltenGamepad can build up a useful easy to read library of files for a wide range of input devices, which might be of interest to other projects.

# Player Numbering and LEDs

Connecting to a slot can be reflected on LEDs on most console controllers these days. Each player number should somehow be associated with: a 4 LED pattern, and an RGB color.

The former should handle going above 4 connected controllers if possible. The latter is useful for PS4 controllers, as well as eventually allowing that information to be used in future configuration utilities.

With the above two features, there will be a disconnect with slot names and numbers. E.g. `virtpad2` might become player #1. It might be nice to allow specifying slots either name or player number.

# Message Buses
Right now, all output is just thrown onto stdout and stderr. A central message system should be built, standardizing the output for various events. 

Perhaps multiple channels, allowing to hide/show specific event types, such as device connections or event remappings.

This should lead to allowing bidirection communication with MoltenGamepad via a Unix Socket.

# Rumble

The main issue here is figuring out which devices are connected to which slot. Need to maintain lists and ensure their safety under multiple threads. Apparently uinput's rumble is still fragile? Would need some testing.

#Plugins

It may be nice to allow for a folder of plugin modules to be read on start up. The main objects a plugin might want to provide:

* A driver (`device_manager` + `input_source`)
* Event translators (either basic or "advanced")

The parsing already has an interface sufficient enough for many translators, just needing to upload its desired arguments to the parser. The driver interface is currently quite lacking in allowing a driver to maintain its own preferences/configuration settings.

With complicated event devices including gyroscope or acceleration sensors, it is unlikely I can code the appropriate translations. But some one else might, and possibly do it in a way that generalizes across devices with such sensors. Plus an easy plugin interface would allow for some wild input behaviors, but only for those who want them. 

Some examples:

- An input translator that runs a shell command. For someone running MG as root, it would be best not to have this.
- A specific driver for USB devices, pulling in libusb dependencies only for the plugin. This might be a driver for a steam controller, or a Wii U gamecube adapter.

# Smarter Slot Allocation

Right now, MG does a first-come first-served allocation of device to virtual pads. Some set ups would actually desire having devices automatically be assigned to the same slots.

- An arcade machine, with a "keyboard" arcade panel plus game pads. The most intuitive behavior is likely having the arcade panel be fixed in slots, and the game pads mapping to those same slots as pads are connected/disconnected.
- Weird input devices like the Wii Balance Board. This device is almost useless on a slot by itself, but can be fun when combined with a controller.

Loose Idea: Let every input source declare an arbitrary type. Let each slot default to accepting one device of each type.

Loose Idea: Let devices request a specific slot for consistent ordering, like an arcade panel or a controller hub with numbered ports.

# Input mapping layers/modes/shifts/???

I am not sure what to call these, but essentially the behavior of letting a button change the layout/meaning of other buttons, like a shift key.

The main problem here is designing a nice syntax for this, along with the `event_translator`s required to change modes (such as cycling through layouts, or only while held, etc.)

`<profile>.<shift name>.<event> = ...` is simple, but complicates the logic of shuffling values around depending on how many dots we find. So far this is the best I've come up with. The user should be able to skip naming a shift, an implicit `default` shift.

In profiles, shifts should have string identifiers, so it is clear that this a `driving` mode or some such. Internally, this may be mapped down to integers in the parse phase. I think it is reasonably to request that a profile declare upfront which/how many shifts it wishes to allocate.

# Ideas on translators

Many of these would likely involve introducing an init-phase where the translator is allowed to bind to its owner. These are generally pipe dreams rather than priority features.

basic translators:

- calibrated versions, like a `btn2axis` where one specifies the value on press and release. Possibly even one sided, such as sending no event at all when released. Similar versions for the other translators.
- `axis2axis` with more complicated response curves.
- an axis-to-buttons method that supports redirecting to other event translators.
- run a shell command
- meta events, like changing to a different profile or slot. These ones are likely more complicated than their worth.
- different event firings, such as a press leading to a fixed-width press, or an autofire functionality.

advanced translators:

- `<device>.(axis1,axis2) = square(axis_trans1,axis_trans2)` to convert circular axis limits to square ones. Rather than try to feed the new event values back to the device, it is likely sufficient to just let this advance translator handle it, and let `<device>.axis1 = nothing`
- The square-to-circle version of the above.
- `<device>.(up,down) = cycle(event1,event2,...)` to let two buttons cycle through events, like the number keys in an FPS with multiple weapons. (Obviously this cycling behavior would be useful else where too.)
- `<device>.(event,event,...) = cheatcode(...)` to allow an event only after a successful sequence of inputs.
- A two-axis setup for pressing two buttons, where by tilting one or both buttons may be pressed.
- A axis-with-a-toggle-button set up, like gyroscope controls only when a button is held

# Axis Calibrations
This is a crazy idea, but potentially useful. Create a framework in `input_source` for axis events to be calibrated. Note that this must occur prior to event translation! Ideally this should allow for per-device calibrations rather than just per-driver.

Should allow for changing the max/min, the effective deadzone, and centering.