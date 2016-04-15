Scratch space for keeping track of some planned major refactorings.

# Input Source Creation
Currently drivers perform a series of steps when creating `input_source` objects that really should be unified and tidier.

* Getting/allocating a device name. Make it a `std::string`. Let the `moltengamepad` object handle the numbering, not the driver. It's okay if this is inefficient, adding devices is not considered time critical.
* (Optionally) asking for a slot assignment on device connection.
* (Optionally) starting the device's own thread.
* Loading the driver profile
* Registering the device with the `moltengamepad` object.

# Driver methods

Many of the methods of a `device_manager` are glorified "update your profile, and all your devices' profiles". A proper profile subscription framework should reduce this boilerplate. Make devices subscribe to the driver's profile. This requires making devices present a profile interface.

Implement a generic `for_all_devices` method. This can supplant the need for a function to list all devices.

Ideally a manager should require just defining the following:

1. Take a udev device ref, see if we wish to claim it. If so, create some input source(s) from it.
2. Report all possible device events under this driver as pairs `(event_name, event_type)`, where type is key/axis/rel/option. (Perhaps options should be reported in a separate list.) (Perhaps descriptions as well. Devices should be able to present more specific descriptions)
3. A way of iterating over devices. 
4. (Future) report/handle driver-level options, such as automatic slot allocations.

# Split `event_change.h` into subfiles

It has become too large, and perhaps also use some macros to make the event translation logic less boilerplatey.

# Clean up the generic driver

There is a separation of a generic file, which controls a device node for reading, and a generic input source, of which a generic file may have several.

The former's purpose/methods is a bit muddled, and likely shouldn't just be thrown in the header file.

# The input source internal message passing

The concurrency model assumes the input_source has complete exclusive ownership of all pointers relevant to translating events. This means other threads must interact via some message queue that the device thread reads. This has lead to an internal pipe that can read fixed-size structs.

This code has been quite ad-hoc, with functionality slowly growing. It's a mess.

Properly rewriting this shouldn't be too hard, just do a dispatch rather than shoving all the logic in the epoll read loop.

# Explore libevdev
Interacting with evdev devices directly isn't too bad, but this library should be a safe dependency.

It likely won't reduce code complexity too much, but the big gain is robustness. If we let the buffers on the evdev device nodes fill up, the current code will start dropping events, which is bad.