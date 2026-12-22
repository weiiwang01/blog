+++
date = '2026-12-13T20:16:52+08:00'
title = "Trilithon Magi: world's smallest Raspberry Pi cluster"
slug = "trilithon-magi"
draft = false

categories = ["hardware"]
tags = ["trilithon", "magi", "raspberry pi"]
showtoc = true

summary = """
Trilithon Magi is a free and open-source three-node Raspberry Pi cluster with \
a built-in Ethernet switch and three SSDs, powered by 20V USB PD. Two \
Trilithon Magi clusters can also be connected to form a unified six-node \
cluster using the world’s first USB-C Ethernet alternate mode. With a PCB size \
of 122 x 85 x 9.8 mm, Trilithon Magi is the world’s smallest Raspberry Pi \
cluster, and probably the highest-density Pi cluster. Albeit small, the Magi \
cluster packs all the features of a cluster: redundant USB PD power supplies, \
full-size 2280 SSDs, a 1G Ethernet switch connecting all the Pis, a 2.5G \
cluster-to-cluster interconnect, and an on-board BMC for out-of-band \
management locally or remotely using SSH.\
"""

[cover]
image = "magi.jpg"
alt = "Trilithon Magi Raspberry Pi cluster"
relative = true

+++

{{< youtube yK_otZVG5SU >}}

I’ve always wanted to build a Raspberry Pi cluster. But I really don’t want one
of those bulky ones with multiple Raspberry Pis bolted together and connected to
a switch. There are just too many wires, and it feels a little too messy. And
one day, when I was packing my passport for a trip, I suddenly realized that,
hey, a passport is actually three Raspberry Pi compute modules wide (I was
working on another compute modules carrier project at the time, which I’ll
probably talk about another day). I bet I could fit three Raspberry Pi nodes
onto a passport-sized PCB, and that was how the first version of the Trilithon
Magi cluster came about. Recently, I finished a complete redesign for Trilithon
Magi v2, and I think maybe it’s finally time to share it with the world.

Trilithon Magi is a [free and open-source](https://github.com/weiiwang01/magi)
three-node Raspberry Pi cluster with a built-in Ethernet switch and three SSDs,
powered by 20V USB PD. Two Trilithon Magi clusters can also be connected to form
a unified six-node cluster using the world’s first USB-C Ethernet alternate
mode. With a PCB size of 122 x 85 x 9.8 mm, Trilithon Magi is the world’s
smallest Raspberry Pi cluster, and probably the highest-density Pi cluster.
Albeit small, the Magi cluster packs all the features of a cluster: redundant
USB PD power supplies, full-size 2280 SSDs, a 1G Ethernet switch connecting all
the Pis, a 2.5G cluster-to-cluster interconnect, and an on-board BMC for
out-of-band management locally or remotely using SSH.

![Trilithob Magi cluster](magi.jpg)

## USB-C Power

I really like USB-C. I know USB-C is not as robust or able to take a lot of
abuse as USB type-A, but the dandified nature of USB-C really fascinates me. I
also have a burning hatred for traditional black brick power supplies, you know
the ones typically attached to a barrel jack. USB-C accessories, like USB-C
chargers and USB-C power banks (thanks to all the phone and laptop companies
using USB-C), are much prettier and more compact. So, of course, I am using
USB-C PD as the power supply for the Magi cluster.

But a lot of products with USB-C don’t really use the full potential of USB-C.
Examples include USB-C ports that only support USB 2.0, or different USB-C ports
having different capabilities (like only one port supporting USB PD while the
other is data only). These are mostly compromises due to cost. As adding USB 3.0
to a USB-C port requires a mux to switch the signals depending on the
orientation, whereas USB Type-A only requires a passive connection thus much
cheaper. The similar justification applies to having only one port support USB
PD power input. But since I am making a new product for myself, why am I making
compromises?

On the Magi cluster, the two USB-C ports are mostly symmetrical. They both
support 20 V 5 A power input and 5 V 3 A power output, as well as 5 Gbps USB 3.0
connectivity to the Raspberry Pi unit, which allows you to connect USB devices
to the Magi cluster.

The problem is that with two power inputs, you can’t just wire the two power
sources together and call it a day, for obvious reasons. The bare minimum you
need to combine two power sources is called power ORing, which, as its name
suggests, provides an OR function for multiple power sources. This means that if
any of the inputs are true, the output is true. The simplest implementation of
power ORing is to just put a diode in series with each input bus and connect the
cathodes of all the diodes together as the output. The problem with using diodes
is that, even with a Schottky diode, there is still a forward voltage drop of
about 0.2 to 0.4 V. At the designed input current of 3 A, this can cause up to
1.2 W of power dissipation in the diode, which is wasteful and difficult to
cool.

But fortunately, there’s a class of devices called ideal diodes. To oversimplify
it, it’s basically a comparator that shuts down the MOSFET during reverse
current situation. And it acts like, well, an ideal diode without any forward
voltage drop. And no forward voltage drop means no power loss (there’s still a
little due to the ON-resistance of the MOSFET, but that’s much less compared to
a diode).

![Basic power muxing](power-muxing.jpg)

Another benefit of using the power ORing architecture is that Trilithon Magi now
has a redundant power supply. If you have two power supplies connected to
Trilithon Magi, then when any of them fails, the other can immediately take over
without causing any interruption to the services. Yeah, enterprise!

I picked TI’s TPS259470 23 V, 5.5 A eFuse as the ideal diode, which is a very
small but versatile chip with ideal diode, overvoltage protection, overcurrent
protection, and soft-start features. In the end, I am using seven of them in
each Magi cluster, not just for ideal diodes, but also for high-side switch
functionality. I really love this chip and hope TI can make a new one that
supports the 28 V USB PD EPR range.

The Magi cluster power ORing/muxing is actually a little bit more complex than
simple power ORing, as it uses priority power muxing. The bottom-right USB-C
port input has higher priority than the top-center USB-C port input. And that
means when the bottom-right USB-C port input is active, the top-center port’s
power input is actually switched off. The reason for this configuration is that
during cluster interconnect mode, each cluster will use its local supply first
if able before drawing power from the other cluster.

One drawback of priority power muxing is that the ideal diode I am using, the
TPS259470, has about 90 microseconds of delay to switch on. And during the
switchover from the primary to the secondary supply, the system will have a 90
microsecond gap where the primary power input is lost and the secondary power
input hasn’t started yet. To solve this problem, I need to add some hold-up
capacitors to hold up system power during this gap. And that’s what the
capacitor bank at the bottom right of the board does. I really don’t want to use
electrolytic capacitors because the electrolyte can dry out, and I don’t really
want to have “planned obsolescence” in my product. But it’s really difficult to
stack up enough ceramic capacitors to achieve the required capacitance, as this
is a 20 V rail, which means that the DC bias of the ceramic capacitors is eating
away most of their capacitance here. In the end, I found some solid state
capacitors, which are a type of electrolytic capacitor with a solid electrolyte
that is less likely to dry out, giving them a much longer lifetime (10+ years),
which should be a good enough compromise.

So here’s the test of the redundant power supply switchover. As you can see
here, the main 20 V bus holds up at about 17 V during the primary to secondary
switchover, at the cluster’s designed maximum load of 50 W.

![Priority power muxing switchover](priority-power-muxing-switchover.jpg)

## Board management controller (BMC)

Because of the size of the cluster, it’s very difficult to add individual
console access for all the units using conventional connectors like DB9 or RJ45.
To compensate for that, I added board management features to the onboard
microcontroller to provide console access to all three units from the board
management controller console. Basically, the microcontroller’s three USART
devices are connected to the serial consoles of the three units, and the
microcontroller simply exposes itself as a USB CDC serial device and acts as a
“bridge” to the units’ serial consoles.

This is not something new, as there was something similar in the last generation
of the Magi cluster. But I noticed that I would have one additional unused
Ethernet port on the new Ethernet switch I am using in the new generation of the
Magi cluster. So I thought maybe I should also add remote access capabilities to
the BMC. I found a SPI-to-Ethernet chip, the CH390, which comes in a package as
small as 4 × 4 mm, making it very easy to add Ethernet capability to any
microcontroller, even with very little board space.

With the new Ethernet capability, the microcontroller can now support remote
management! The first remote management protocol I am using is just regular SSH.
As I am already providing a management console shell over USB, it’s very easy to
reuse the code to provide the same management shell over SSH. I am really
surprised that I can run a fully featured, standard SSH server using wolfSSH on
a microcontroller with only 144 KB of total memory and a 64 MHz CPU. But it’s
really close, and I have only about dozens of kilobytes left for my controller
management logic. This really makes you very conscious of memory usage when
writing code. For example, in the CH390 device driver, I have to pay attention
to write Ethernet frames directly from the device into lwIP’s internal buffers,
so I can save about 1.5 KB of memory for the Ethernet frame buffer. And when
parsing commands in the management shell, I can’t keep a full command line
buffer (the largest command input I was planning to add takes about 2 KB, for
setting TLS certificates), so I basically only keep a small line buffer, which
is necessary to allow the user to edit the line, and parse the command one
character at a time using a state machine.

One very important problem with implementing cryptography for SSH on
microcontrollers is that it’s very difficult to implement a good random number
generator on microcontrollers, as they are designed to be very deterministic,
even more so than normal computers. And good randomness is the key to basically
all modern cryptography. I originally wanted to solve the problem by replacing
the microcontroller I am using, the STM32G0B1, with the STM32G0C1, which is a
variant of the same microcontroller but with a hardware random number generator
and an AES accelerator built in. It can solve the problem, but since very few
people are using the STM32G0C1 variant, its availability from my local vendor is
pretty poor, and the price is also pretty high. I actually found that adding a
dedicated security chip like the ATECC608 is actually cheaper than switching
from the STM32G0B1 to the STM32G0C1. And the ATECC608 supports the single-wire
protocol, which can be implemented using half-duplex USART on STM32 devices and
only occupies one GPIO pin, so it’s easy to add and route on the PCB. A hardware
security chip like the ATECC608 also solves another issue: private key storage.
With that, private keys stored inside the security chip cannot be dumped even if
you have full control of the security chip or the microcontroller. This protects
the private keys while allowing me to provide free and open-access firmware.
Another advantage is that the ATECC608 provides hardware acceleration for
elliptic curve algorithms, which is very helpful for the poor 64 MHz CPU. This
can reduce the SSH handshake time from a few seconds using the CPU to less than
a second using the ATECC608.

Here’s an example of using the USB management console to turn the power of a
unit off and back on, then access the Linux console.

![Magi serial console](magi-serial-console.gif)

I can also do it over network using SSH:

![Magi SSH console](magi-ssh-console.gif)

## Cluster interconnect and world’s first USB-C Ethernet alternate mode

You know what’s better than a 3-node cluster? A 6-node cluster. Back when I was
working on the first version of the Magi cluster, I was already exploring the
idea of connecting two Magi clusters to form a unified 6-node cluster. The
connection must be elegant and easy to use, capable of transmitting Ethernet
signals between the two cluster switches and power between the two clusters at
the same time. In the first versions of Magi, I was just using a 2.54 mm pin
socket for the cluster-to-cluster connection with Ethernet over twisted pair and
passive PoE. But pin sockets are just so bulky, taking up a lot of board space,
and the pins are spaced so far apart that the signal integrity of high-speed
signals is really just held together by hopes and dreams. When I was designing
the second generation of Trilithon Magi, it hit me: you know what else carries
high-speed signals and power at the same time? That’s right, USB-C!

![Magi cluster interconnect](magi-cluster-interconnect.jpg)

And it’s completely legal to pass Ethernet signals through USB-C cables. It’s
called USB-C alternate mode, and in Magi’s case, it will be the world’s first
USB-C Ethernet alternate mode. You are probably familiar with USB-C DisplayPort
alternate mode, which is used to connect your laptop to a monitor using a USB-C
cable. In that case, the signals carried through the super speed differential
pairs inside USB-C cables are DisplayPort video signals. In the case of USB-C
Ethernet alternate mode, the signals carried through the super speed pairs are
Ethernet signals.

Originally, I was planning to pass 1000BASE-T signals in USB-C alternate mode.
But the problem is that to achieve speeds of 1000 Mbps or above, you need four
twisted pairs. And USB-C super speed cables may only have two super speed pairs
inside instead of four. In that case, USB-C Ethernet alternate mode will be
downgraded to 100 Mbps. There are single-pair Ethernet standards that use only
one twisted pair, like 1000BASE-T1, but that’s really exotic, expensive, and
difficult to find. Besides that, basically all signal muxes on the market
designed for USB-C alternate mode have a maximum common-mode voltage of 2 V,
which is enough for USB super speed or DisplayPort, but not enough for all the
BASE-T Ethernet standards.

Fortunately, Ethernet doesn’t just run over twisted pairs. If you’ve used
high-speed Ethernet before, you’ll know that many high-speed Ethernet
connections actually use SFP interfaces. And inside SFP interfaces, the protocol
used is SGMII (Serial Gigabit Media Independent Interface). And the SGMII family
actually uses two differential pairs (a TX pair and a RX pair). What’s even
better is that SGMII has a common-mode voltage of 1.2 V, perfectly under the
limits of commercial alternate mode signal muxes.

This means that with USB-C Ethernet alternate mode, I can effectively use a
USB-C cable like an SFP DAC cable to transmit high-speed signals between two
clusters. The switch I use, the RTL8367S, even supports an overclocked 3.125 GHz
SGMII mode, which can provide a 2.5 Gbps cluster interconnect!

![USB-C is the new SFP DAC](usb-c-is-sfp-dac.jpg)

Here are some test results of the cluster-to-cluster interconnect running at the
full 2.5 Gbps speed.

![Cluster interconnect iperf](cluster-interconnect-iperf.jpg)

I feel like there’s really a lot of potential for the new USB-C Ethernet
alternate mode, as Ethernet always misses a true small form factor connector,
and the new USB-C Ethernet alternate mode can be that. I have defined the
physical protocol for the USB-C Ethernet alternate mode (SGMII, and potentially
USXGMII in the future, to provide 10 Gbps) here. But a lot of details about the
alternate mode are still undefined. For example, how should the USB PD protocol
exchange work to set the protocol, mode, speed, etc? And should we use the USB-C
SBU for MDIO or for the I2C interface inside the SFP? I feel like it would be
really good if IEEE could get down to standardizing the USB-C Ethernet alternate
mode protocol, just like VESA did for the DP alternate mode. So if you see this,
IEEE, maybe call me :)

Other than carrying Ethernet signals, USB-C also provides bidirectional power
between the two clusters. So whenever one cluster is powered by an external
power source, it will share the power with the other cluster. And if both of
them are powered, they will form a redundant power supply. This is implemented
by, you guessed it, ideal diodes.

![It's all ideal diodes](its-all-ideal-diodes.jpg)

## Thermal and enclosure

The Trilithon Magi cluster's heat sources (compute modules on the top side and
SSDs on the bottom side) are all coplanar, so it’s very easy to design a thermal
solution for the Magi cluster. Just sandwich the Magi cluster between two metal
plates.

So I designed a CNC-machined aluminum enclosure for the Magi cluster that
doubles as a heat sink. The bottom case will serve as the heat sink for the
SSDs, while the top lid of the enclosure will serve as the heat sink for the
compute modules. Here are the enclosure and the exploded view I made using the
new FreeCAD assembly workbench.

![Magi enclosure](magi-enclosure.jpg)

I also made a variation of the enclosure with large thermal fins for enhanced
thermal performance. And the design is parameterized, so you can adjust the fin
height to achieve whatever thermal performance your heart desires.

![magi-thick-enclosure](magi-thick-enclosure.jpg)

## Future work and plan

The priority now is to finish the firmware, as a lot of the features I want are
still not implemented, such as VLAN management for the switch and possibly HTTPS
API controls if they can fit within the microcontroller's memory.

I also need to work on a new revision of the Magi cluster, with more optimized
PCB routing and some new hardware features. For example, I am thinking about an
externally controlled mode, which would allow a more powerful external device
(maybe a MPU) to control the BMC and the entire cluster over the 8-pin extension
header on the board. Also, due to the recent news about the potential
vulnerability in the P-256 elliptic curve algorithm, I might need to switch to a
new cryptographic chip that supports at least the P-384 curve. I am thinking
about the Microchip TA100, but the TA100 is more expensive and less readily
available than the ATECC608, which is really annoying.

So stay tuned for future project developments! You can follow my YouTube channel
or this blog for updates and check out
my [GitHub repository](https://github.com/weiiwang01/magi) for the hardware
design and firmware source code. I have also created
a [discord server](https://discord.gg/MGsmVCfWBw) to discuss the Trilithon
project, so feel free to join if you are interested.
