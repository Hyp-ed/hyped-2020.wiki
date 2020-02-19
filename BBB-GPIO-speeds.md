# BeagleBone Black's GPIO R/W Speeds

Protocols like I2C/SPI/CAN/UART ultimately work using digital pulses. However, there are hardware buffers which can handle a number of pulses before the CPU needs to step in to do anything. Working with GPIO requires CPU's attention for each change in the digital signal.

Following things are worth testing:

1. [How fast can BBB count pulses?](#counting-speed) (At what frequency does it start missing some of the pulses?)
2. [What is the shortest pulse that BBB can reliably register?](#pulse-width)
3. [How often can BBB reliably update a GPIO output?](#output-frequency)

For reading (1 & 2), interrupts can be used for significant improvement over polling. For outputs, [PWM](https://learn.sparkfun.com/tutorials/pulse-width-modulation/all) can be used to produce well-timed waveforms. Direct pin manipulation would achieve much less precise timing but could give better control over the number of pulses sent for example.

## Counting speed

> _How fast can BBB count pulses? (At what frequency does it start missing some of the pulses?)_

This is important for applications like counting wheel rotations.

### Test specifications

#### Prerequisites

* BBB with code to count pulses while simulating a realistic competition load
* A way to generate known number of pulses at various frequencies (e.g. Arduino)
* _TODO: Update the above with what was actually used and include more items (even things like GPIO wires, resistors, breadboards,... whatever was used_

#### Variables

* **Dependent variable**: Number of pulses counted by BBB
* **Independent variables**:
  * Frequency of input pulses
  * BBB load - should be at least as high as during an actual run
* **Controlled variables**:
  * Number of pulses created - the CPU may not always pay attention to GPIOs so the tests should be long enough for worst-case scenarios to occur (probably between several seconds and a minute)
  * Pulse width - probably keep constant, 50% duty cycle (signal high and low for equal amount of time)

#### Objectives

* Primary: Determine maximum input frequency at which the number of pulses counted by BBB exactly equals the number of pulses created
* Secondary: Gauge the impact of BBB CPU load on the counting performance

### Test procedures

#### Generating pulses

_**TODO:** Replace this section with descriptions of the actual implementation._

One option is to use Arduino to generate known number of pulses at a given frequency (since it doesn't have an OS, the timing will be much more precise than with BBB). However, we still need to verify the generated signal is as expected, especially at very high frequencies (my guess is that problems would start arising around 10 or 100 kHz range).

**Inputs** to the Arduino program may consist of desired frequency and desired duration of the test. (Duration is what we really want to get right, number of pulses doesn't matter as long as we know it and can compare.) These can be hardcoded constants or inputs from buttons/potentiometers (former requires constant recompiling, latter has more involved setup in terms of wiring).

The program should report the actual number of pulses sent, the actual time it took to send them, and the average frequency calculated from the two. (This helps to check that the generated signal is roughly as desired. For a more rigorous check, we can use a logic analyser (Brano has one) or an oscilloscope.)

There [seems to be a way](https://arduino.stackexchange.com/questions/38553/how-do-i-generate-exact-number-of-pwm-pulses-in-arduino) to generate fixed number of pulses using PWM. This may be needed if we want to go to very high frequencies. Otherwise, it's probably easier to do something like
```c++
  digitalWrite(pin, LOW);
  delayMicroseconds(half_period);
  digitalWrite(pin, HIGH);
  delayMicroseconds(half_period);
```

#### Counting pulses

_**TODO:** Replace this section with descriptions of the actual implementation._

This could be implemented in a `run/test_gpio_read_speed.cpp` or something. In the most important case, we want to simulate a realistic load on the BBB so we should do everything that `run/main.cpp` does. Additionally, we can also run the counter alone without any other load, or we can add a thread with a simple infinite loop in it that would keep the CPU load at 100%.

The [stripe counter implementation](https://github.com/Hyp-ed/hyped-2020/blob/develop/src/sensors/gpio_counter.hpp) from previous years might be useful.

#### Test execution

This is a step-by-step guide for executing the test. _**TODO:** Update it based on the actual implementations of the stuff discussed above.It's just a proposal/example for now._

1. Make sure the Arduino has the appropriate sketch flashed to it [_**TODO:** add link_]
2. Power on the BBB
3. Make sure the BBB has the `./hyped` executable compiled from correct `MAIN`
4. [_**TODO:** wiring instructions_]
5. Power on the Arduino (and wait until the output is stable (i.e. no pulses are being sent)?)
6. Start the `./hyped` executable
7. Trigger the sending of pulses from Arduino [_**TODO:** How exactly? e.g. reset button or other input_]
8. Check whether the BBB counted all pulses. If so, increase the frequency on the Arduino and repeat steps 5-8
9. Record the highest frequency that worked and the one that did not

### Results

Only few preliminary tests have been carried out. We should add more in the future.

* Polling counter, 1 busy thread, 100Hz for 10s: 2 runs, counted 804 and 797 out of 1000 pulses
* Polling counter, 2 busy threads, 100Hz for 10s: 1 run, counted 565 out of 1000 pulses
* Interrupt counter, 2 busy threads, 100Hz for 10s: 3 runs, counted 998, 1000 and 1000 out of 1000 pulses
* Interrupt counter, 2 busy threads, 200Hz for 15s: 1 run, counted 3000 out of 3000 pulses
* Interrupt counter, 2 busy threads, 200Hz for 15s, intermediate count printed twice: 1 run, counted 2992 out of 3000 pulses

For reference, [this version](https://github.com/Hyp-ed/hyped-2020/blob/9199ed5f512fd5510b30d469139b5beadcdc2b5f/run/demo_gpio_counter.cpp) of the code uses `SimpleCounter` class which is the _polling counter_ above. [This version](https://github.com/Hyp-ed/hyped-2020/blob/c641ae9f95492fb857d46b428206e4f5cbb6f636/run/demo_gpio_counter.cpp) was used to test the _interrupt counter_ implementation.

## Pulse width

> _What is the shortest pulse that BBB can reliably register?_

This is especially relevant for stripe counter where the pulses come at a low frequency but they can be extremely short.

This test will be essentially the same as the previous one with the only difference being that we would decrease the duty cycle instead of increasing frequency. The frequency should probably be the highest safe one identified above or a bit lower.

It is unlikely that short pulses will be a problem (if BBB uses interrupts) so we might need to make the Arduino work really hard to make it interesting. The calls to `digitalWrite(pin, value)` are a bit slow but there is a [faster tho less safe method](https://www.arduino.cc/en/Reference/PortManipulation).

## Output frequency

> _How often can BBB reliably update a GPIO output?_

I don't think we have a direct use for this yet. However, it can help us understand how often a thread gets to run and for how long can it be waiting. (I think the idle time was up to several ms when we tested it with Martin two years ago.)