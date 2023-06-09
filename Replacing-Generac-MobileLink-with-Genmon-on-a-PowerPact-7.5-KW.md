# Overview
Generac supplied a MobileLink cellular modem for remote monitoring of many of its generator models. The original MobileLink module was obsoleted by the sunsetting of 2G networks starting in 2022. As of this writing, Generac has not offered an alternative to MobileLink for the PaowerPact 7.5 KW models. This makes Genmon an attractive alternative. This wiki entry documents the steps to retrofit the MobleLink with a Genmon setup using the existing cable.

It makes sense to re-use the existing cable because it has shielded signal leads for noise immunity and a separate cable for the battery connections, including an inline fuse for circuit protection.

**NOTE: You will be proceeding at your own risk. The authors assume no responsibility for damage or injury if you make a mistake. If you are not sure you want to undertake this project alone, seek professional help, such as a licensed electrician.**

# Initial Steps
1. Verify that the PowerPact has a compatible controller - the panel should resemble this:

![IMG_0655](https://github.com/wtnh/genmon/assets/15315039/6ec360a8-6e58-4d15-b3ab-9e9056531d67)

2. Gain access to the battery compartment by removing the two screws holding the metal partition in place.
3. Verify that there is an 8-pin Molex Minifit Jr connector on the underside of the controller where the cable from the MobileLink plugs in. This will ensure the rest of the procedure has a good chance of success.
4. If you have not already done so, obtain a Raspberry Pi and a Hat module from the [PintSize.Me store](https://pintsize.me/store/ols/products/generator-hat/v/ZGI-Gc). Install the Genmon software according to the [https://github.com/jgyates/genmon/wiki/3.3--Setup-genmon-software](https://github.com/jgyates/genmon/wiki/3.3--Setup-genmon-software). This example uses a Pi Zero W (built-in Wifi) and the PintSize.Me pHat:

![IMG_0673](https://github.com/wtnh/genmon/assets/15315039/167af138-d895-4d8e-ba7a-e1aa885823b1)

5. Remove the fuse on the controller front panel, turn off the circuit breaker, and disconnect the wires to the positive battery terminal.
6. Remove the old MobileLink module and disconnect its 6-pin connector.
7. Make sure you understand the existing wiring for the MobileLink before proceeding - we will be reusing the existing cable.

[NB - If you want to make your own cable from scratch see ["Making a Cable" in the project wiki](https://github.com/jgyates/genmon/wiki/3.1--Making-a-Cable)]

<img width="546" alt="Generac existing" src="https://github.com/wtnh/genmon/assets/15315039/8235b8ed-65e1-4369-96ad-bc99f1b96ff7">

8. You are going to be cutting the wires going into the 6-pin Molex connector that was plugged into the MobileLink. You will need several items: wire cutters, wire strippers, a Molex-compatible crimping tool, a set of Molex Minifit Jr female pins (at least 7), and a Molex Minifit Jr male shell. A kit of Molex parts is [available here](https://www.amazon.com/gp/product/B07517JSZ3), or you can get them from sources like Mouser or Digikey.

![IMG_0658](https://github.com/wtnh/genmon/assets/15315039/f5150c42-dedd-440c-9f37-5d4807c2295e)

9. You will be re-pinning the wires from the old 6-pin connector and inserting them into the new 8-pin connector as follows:

<img width="510" alt="repinning" src="https://github.com/wtnh/genmon/assets/15315039/71f36af5-f62f-4b3c-a700-49b0786f3c3b">


10. Here is an example of how to crimp on new pins, one at a time, and inserting them into the new shell:

![IMG_0671](https://github.com/wtnh/genmon/assets/15315039/ab023b31-1adb-47e0-bbd2-2f6f4965b837)





