# How do I find pin 1?

Typically, components will have a marker similar to this:

![image](https://github.com/user-attachments/assets/f49b7645-6d1a-46e9-b13d-93b6198a610c)

*Image from Texas Instruments*

But sometimes the marks are hard to see, especially with small components. Sometimes you can pull up the datasheet for your given part, and it might include near the bottom how the parts are packed in the reel. Here's the example for the TPS22917 that's used on the AGBM boards:

![image](https://github.com/user-attachments/assets/2c127cfa-d625-4278-8d10-226771bd903c)

Failing all of that, you can try putting some white paint on top of the component using a paint marker, and then cleaning it off with isopropyl alcohol and a q-tip. (In this example image, pin 1 is the top-right pin)

![image](https://github.com/user-attachments/assets/a13591c3-9927-4b1c-8fde-2d747a12acf3)

# What does the dot code mean?

You might have noticed the dot code on the AGBM boards - this was taken directly from Nintendo's original design! I am using this code to indicate the revision of the circuit boards.

![image](https://github.com/user-attachments/assets/3ce53198-6fa5-4591-b50a-4588fa39e0b3)

The number in the middle indicates the year. There are 12 columns - each correspond to the month of the year. The 3 rows indicate a third of the month. So, in this example, the dot in the middle of the fifth column indicates this is the revision from the second third of May in 2026.

# Why do you keep telling me not to make the lithium-ion version(s) of the AGBM? Why did you even make it?

When I first started working on the project, I thought a lithium-ion battery would make my life easier in terms of powering the project. My initial tests with AAs were not very successful. This is one reason I was working on and off the project for years - I didn't want to release a project that *required* a lithium-ion battery. I work with batteries on a daily basis at my full-time job, and they are *scary* when they fail. Even scarier are unbranded batteries from AliExpress - many of those are suspected quality control rejects from other companies. I would *not* use one of those in any of my consumer electronics! So you really need to do this at your own risk. Luckily, a name-brand battery from Jauch was available, but even then: I am but one hobbyist, making things in my room. The batteries and battery management systems you use in devices every day are created by engineering teams and produced by corporations who do rigorous testing on products they sell (or, at least, they are supposed to).

Therefore, for projects you assemble yourself, it is 100% up to you to safely manage these batteries, and know what you are doing, and know what to look out for with the batteries you purchase. This circuit board works for me, but as I am only one person, I have blind spots and I may have missed something (please tell me if I have). Also, I am confident in my soldering abilities - I am inherently not confident in yours. So, please, understand these risks and proceed at your own peril.

Read this article before continuing down this path: https://batteryuniversity.com/article/lithium-ion-safety-concerns

And... to be honest, if I didn't make it I knew I'd get bothered about it endlessly. People still ask me why I didn't make the [DMGC](https://github.com/MouseBiteLabs/Game-Boy-DMG-Color/tree/main) lithium-ion compatible.

# What does AGBM stand for?

The GBA's code name was AGB = Advance Game Boy.

AGBM can be interpreted either as Advance Game Boy Modded, or Advance Game Bucket Mouse. :)