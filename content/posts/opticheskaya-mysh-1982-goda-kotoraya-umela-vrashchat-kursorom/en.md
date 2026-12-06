![Mouse Systems M1 optical mouse](../../../assets/posts/opticheskaya-mysh-1982-goda-kotoraya-umela-vrashchat-kursorom/54d66084698f0a3a564e761b13ad848f.webp)

There is nothing surprising about an optical mouse today. It has no ball, there are no rollers to clean, and its built-in sensor tracks movement on almost any surface.

But that was not always the case.

In 1982, the American company Mouse Systems began producing one of the first commercial optical mice: the M1. Even then, the device had no moving parts in its tracking mechanism, but it worked very differently from a modern mouse.

It required a special metal pad. Before use, the mouse had to be calibrated by moving it in circles. Inside were four LEDs and a sophisticated optical system. Most surprisingly, the device could detect not only movement across a desk, but also the rotation of its own body.

My collection includes an interesting version of this mouse made for VisiCorp. Let us look inside and see how it all worked.

## **How Mouse Systems began**

In 1980, Steve Kirsch was working with Lisp Machine computers at the Massachusetts Institute of Technology. These machines cost around $100,000, yet despite their impressive capabilities, the mechanical mice made by Jack Hawley were unreliable. Kirsch recalled that sometimes you could move the mouse across the desk while the pointer on screen remained motionless. The contrast between an expensive computer and an unreliable input device made him wonder whether motion could be tracked without any mechanical components.

Instead of a ball, he proposed using optical sensors and a special surface marked with lines. As the mouse moved, the sensors would detect the lines crossing beneath them and determine the direction of travel.

Kirsch developed the idea in 1980, filed patent applications in 1981, and founded Mouse Systems Corporation in 1982 to manufacture optical mice commercially.

The mouse cost about $300. According to its inventor, the company sold roughly 300 to 400 units a month during its first year. It was an expensive peripheral for expensive computers, but the technology proved viable.

## **M1 and VisiCorp: a mouse for a graphical interface**

In the early 1980s, the mouse was not yet a standard computer accessory. Most people used text-based interfaces and controlled software from the keyboard.

Graphical environments gradually began to change that.

One of them was **Visi On**, developed by VisiCorp and released for the IBM PC in 1983. VisiCorp was well known for the VisiCalc spreadsheet, but it was now trying to offer users a complete windowed environment.

![Visi On graphical environment](../../../assets/posts/opticheskaya-mysh-1982-goda-kotoraya-umela-vrashchat-kursorom/a55b7077f2cbd3f4bbb3a7a5114bdfa1.webp)

It was used with a special mouse made by Mouse Systems—essentially an M1 adapted for Visi On.

The device looked rather unusual: a rectangular case with almost vertical sides and two buttons labelled SELECT and SCROLL. The purpose of SELECT is self-evident: it selected objects and commands. SCROLL, however, deserves a closer look.

![The VisiCorp Mouse Systems M1](../../../assets/posts/opticheskaya-mysh-1982-goda-kotoraya-umela-vrashchat-kursorom/c327746c85e6e5b74fe93d1de803b20d.webp)

**Scrolling without a wheel**

The scroll wheel would not appear until much later, but in 1983 VisiCorp already offered a clever way to scroll.

The user held down the SCROLL button and moved the mouse. The contents of the window moved in the corresponding direction—not only vertically, but horizontally as well.

It was rather like moving a sheet of paper around a desk by hand: press the button, move the mouse, and the document seems to move with it.

The Visi On designers deliberately chose this mechanism instead of adding numerous separate controls. In an interview with BYTE magazine, they explained that they wanted one button for selecting objects and the other exclusively for scrolling.

## **How the M1 optical system worked**

Now for the most interesting part: what was inside.

![The optical system inside the M1](../../../assets/posts/opticheskaya-mysh-1982-goda-kotoraya-umela-vrashchat-kursorom/8e8456b780a2171c163cc0c22df1d432.webp)

Unlike a modern optical mouse, which uses a small sensor to capture successive images of the surface, the M1 tracked lines on a special pad.

The circuit board in my example clearly shows two symmetrically arranged groups of LEDs, with two LEDs in each group. It also contains lenses, other optical components, and a photodetector in a metal package at the centre of the board.

**Why did it need four LEDs?**

Two emitted red light and the other two infrared. They were divided into two groups, each observing a different point on the pad.

One group was sufficient for ordinary operation. The second served as a backup: if the first stopped working properly, the electronics could switch to the other one.

There was also a second mode that required both groups. We will return to it shortly.

### **One photodetector, several measurements**

![M1 circuit board and photodetector](../../../assets/posts/opticheskaya-mysh-1982-goda-kotoraya-umela-vrashchat-kursorom/e2883245b0bf7632dd1c832faaabbef2.webp)

This raises an obvious question: if there were two optical groups, why was there only one central detector?

The M1 separated its measurements in time. The LEDs switched on in sequence, while light reflected from the pad travelled through the optical system to the shared photodetector.

The electronics knew which light source was active at any given moment and could therefore distinguish the resulting signals.

The detector itself was not a simple, single photodiode. Kirsch's patented design used a light-sensitive area divided into segments.

The reason for this arrangement was straightforward. As a line on the pad passed beneath the optics, its image crossed the different areas of the detector in sequence.

The order in which the signals changed revealed the mouse's direction of travel. It was effectively an optical encoder, but without a rotating disc.

The entire optical system was controlled by its own microcontroller: the **Intel P8049H**, a member of the 8-bit MCS-48 family. It was essentially a tiny computer on a single chip, with a processor, 2 KB of program memory, 128 bytes of RAM, a timer, and input/output lines.

![Intel P8049H microcontroller inside the M1](../../../assets/posts/opticheskaya-mysh-1982-goda-kotoraya-umela-vrashchat-kursorom/c740b105417ac681b134bee646149378.webp)

The controller coordinated the LEDs, calibrated the optical system, processed signals from the analogue electronics, monitored the buttons, and assembled data packets for the host computer. It also switched between the standard and rotation protocols, automatically changed to the backup optical system if the primary one failed, and provided built-in diagnostics.

## **Why the mouse needed a special pad**

The M1 could not recognise the texture of a wooden desk, paper, or fabric as modern mice do. Instead, it used a specially prepared surface.

The pad was an aluminium plate with a protective organic coating and two intersecting sets of lines. The two sets had different spectral properties.

This explains why the mouse needed two colours of illumination. Lines of one type showed up clearly under infrared light, while the other type was visible under red light.

Mouse Systems documentation states explicitly that the infrared LEDs detected the green lines and the red LEDs the blue ones. In other words, the two colours of light allowed the mouse to isolate two perpendicular coordinate grids in turn.

Imagine moving the mouse to the right. The optical system detects vertical lines passing beneath it, and the electronics increment the X coordinate. Moving it up or down causes horizontal lines to pass beneath the sensor, changing the Y coordinate. The sequence in which separate areas of the photodetector responded to a line revealed the direction of motion.

This was an elegant solution for its time. Instead of recognising an arbitrary surface, the mouse merely had to count lines spaced at known intervals.

Interestingly, part of the pad's pattern could be almost invisible to the human eye. The manufacturer also specifically warned that the dyes used on early pads were sensitive to ultraviolet light.

## **The most unexpected feature: the M1 could rotate**

At first glance, the second optical group appears redundant. If one group could already detect movement along X and Y, why have another? It turns out that it had a second purpose.

**The M1 supported a special rotatable protocol.**

In standard mode, the mouse measured two values: horizontal and vertical displacement. In rotation mode, it transmitted coordinate changes from two separate points at once.

When the user simply moved the mouse across the desk, both points travelled in roughly the same way. But when the mouse was turned around its vertical axis, the two points began moving in different directions. Knowing the distance between them, the computer could calculate the angle through which the body had rotated.

The device could therefore provide three motion parameters:

* displacement along X;
* displacement along Y;
* rotation around the vertical axis.

That was a rather unexpected capability for the early 1980s.

### **Why rotate a mouse at all?**

Imagine a graphics editor. You could not only move an on-screen arrow, but also change its direction by physically turning the mouse on the desk.

Mouse Systems documentation uses control of a rotatable on-screen vector as an example. Potential applications included graphics, drafting, and controlling the direction of objects.

![Diagram of the M1 rotatable protocol](../../../assets/posts/opticheskaya-mysh-1982-goda-kotoraya-umela-vrashchat-kursorom/7e74a86f2f06eaaee26cec64081817a1.webp)

This mode used a special data format. In standard mode, a five-byte packet contained the button state and two successive updates of the X and Y coordinates.

In rotation mode, the same bytes carried the movements of the two separate optical points. Software on the computer then calculated the angle.

The extra capability came at a performance cost. In standard mode, the M1 updated its coordinates up to 48 times per second; using both optical groups reduced that rate to 24 updates per second.

The manufacturer itself noted that most applications did not need to detect rotation and recommended the standard protocol.

I have not yet found documentary evidence of a particular commercial program that used the M1's rotatable protocol. It is therefore best regarded as a genuine hardware feature made available to developers, rather than a common part of the Visi On user experience.

## **A mouse that had to be calibrated**

Another feature of the M1 seems almost unbelievable today: it had to be calibrated every time it was switched on, and this was not done through a software menu.

The 1983 manual instructed users simply to move the mouse in broad circles about 15 centimetres in diameter until the pointer began to respond.

Why? The optical system had to establish suitable signal levels for the LEDs and photodetector. As the mouse moved over the lines on the pad, the electronics gathered information about light and dark areas and determined appropriate trigger thresholds.

This mattered because the absolute brightness of the reflected light depended on the characteristics of the LEDs, the condition of the pad and optics, and other factors.

Under normal conditions, the whole procedure took only a few seconds. If calibration failed, however, the mouse could begin to misread movement.

## **Eight switches inside**

Opening the case reveals another distinctive feature: a bank of DIP switches.

These miniature switches let the user change the device's behaviour directly in hardware. On the M1, they controlled the serial interface speed, data transmission mode, pad orientation, and aspects of motion processing.

Switch 2, for example, enabled the rotation protocol. Switch 5 enabled noiseless mode, in which the mouse tried not to send a stream of tiny coordinate changes while positioned precisely on the boundary of a pad line.

The manufacturer also provided special diagnostic modes. Users could run a self-test and check the range of the LED signals. If a fault was detected, the device emitted diagnostic codes. In effect, the user or service engineer had access to diagnostic tools that are usually hidden inside modern electronics.

## **M2: the next generation, without calibration**

The story of the M1 also shows how quickly Mouse Systems began improving its original design. By the March 1983 technical manual, the manufacturer was already discussing its next model, the M2.

The company promised to reduce the component count by almost half and eliminate many of the M1's shortcomings. The January 1984 M2 manual describes a particularly important change: **the new mouse no longer needed calibration at power-up**.

The manufacturer also stressed that the device adapted itself to the surface it was used on. How was this achieved?

The later development of Kirsch's optical sensors provides a clue. In an interview with IEEE Spectrum, he explained that after the initial design—with its four-segment photodetector and alternating red and infrared illumination—he moved to a different architecture.

It used separate linear arrays of photodetectors for the two coordinates and differential signal processing.

Instead of depending on absolute light levels, the electronics could compare signals from several light-sensitive elements. This made the system far less dependent on selecting a trigger threshold in advance.

And the debug mode was removed too.
