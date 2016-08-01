Scratch space for keeping track of some planned major refactorings.

# Clean up the generic driver

There is a separation of a generic file, which controls a device node for reading, and a generic input source, of which a generic file may have several.

The former's purpose/methods is a bit muddled, and likely shouldn't just be thrown in the header file.

# Explore libevdev
Interacting with evdev devices directly isn't too bad, but this library should be a safe dependency.

It likely won't reduce code complexity too much, but the big gain is robustness. If we let the buffers on the evdev device nodes fill up, the current code will start dropping events, which is bad.