# Overview
Generac supplied a MobileLink cellular modem for remote monitoring of many of its generator models. The original MobileLink module was obsoleted by the sunsetting of 2G networks starting in 2022. As of this writing, Generac has not offered an alternative to MobileLink for the PaowerPact 7.5 KW models. This makes Genmon an attractive alternative. This wiki entry documents the steps to retrofit the MobleLink with a Genmon setup using the existing cable.
It makes sense to re-use the existing cable because it has shielded signal leads for noise immunity and a separate cable for the battery connections, including an inline fuse for circuit protection.

# Initial Steps
1. Verify that the PowerPact has a compatible controller - the panel should resemble this:

![IMG_0655](https://github.com/wtnh/genmon/assets/15315039/6ec360a8-6e58-4d15-b3ab-9e9056531d67)

2. Gain access to the battery compartment by removing the two screws holding the metal partition in place.
3. Verify that there is an 8-pin Molex Minifit Jr connector on the underside of the controller where the cable from the MobileLink plugs in.


5. Remove the fuse on the controller front panel, turn off the circuit breaker, and disconnect the wires to the positive battery terminal.
6. Remove the old MobileLink module and disconnect its 6-pin connector.
7. Make sure you understand the existing wiring for the MobileLink before proceeding - we will be reusing the existing cable.
[NB - If you want to make your own cable from scratch see ["Making a Cable" in the project wiki](https://github.com/jgyates/genmon/wiki/3.1--Making-a-Cable)]
<img width="546" alt="Generac existing" src="https://github.com/wtnh/genmon/assets/15315039/7f34dd30-b623-42ee-ab71-8226613c6017">

8. You will need to cut the wires going into the 6-pin Molex connector that plugged into the MobileLink.