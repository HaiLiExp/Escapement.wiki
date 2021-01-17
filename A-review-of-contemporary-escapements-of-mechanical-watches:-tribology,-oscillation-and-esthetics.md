Swiss lever escapement - self starting, anti-shock and "detached"

The Swiss lever escapement is the most widely used escapement for mechanical watches. It is composed of an escape wheel, a lever, a balance wheel and a hairspring. The balance wheel has a small plateau with a notch, and an impulse pin made of ruby. The following animation illustrates the motion of the Swiss lever escapement. The hairspring is not simulated, instead, it is modeled as a torsional torque linearly dependent on the deviation angle from the equilibrium position. The spring constant is chosen as 0.00001 merely to have a convenient oscillation period for the animation purpose. The damping coefficient is chosen to be 0.0000001. The material of the balance wheel is beryllium.

![](https://user-images.githubusercontent.com/71226859/104595654-2f510a00-5673-11eb-8bbc-ab4b345d008d.gif)

The first impression would be, the Swiss lever escapement is self starting. The initial angular position of the balance wheel is set to be 90°, and the equilibrium position of the balance wheel is set on the line connecting the rotating axis of the balance wheel and that of the lever. The escape wheel constantly applies torque pulses to the balance wheel during the impulse phase when the tooth of the escape wheel pushes the pallet jewel, and the pallet fork pushes the impulse pin. Kinetic energy is accumulated in the balance wheel, and its amplitude of oscillation increases. Asymptotically, the amplitude reaches its equilibrium value when the energy consumption (by damping of hairspring and friction in the jewel bearing) rises to the level of the input energy. The torque on the balance wheel is set to 0.0025 N.mm. Together with the damping coefficient of the hairspring, the stable amplitude of oscillation is determined to be approximately 130°. This value is notably smaller than a real watch, which ranges from 220° to 300°. This self-starting function has a prerequisite, the friction forces (between the pallet jewel and the tooth of escape wheel as well as in the bearings of lever and that of the balance wheel) do not stop the rotation of the lever completely. In this simulation of demonstration purpose the friction is completely neglected.

The geometry of this escapement is taken from gracad [1]. The original geometry cannot be used directly due to interferences between the small plateau on the balance wheel and the fork on the lever. The diameter of the small plateau is reduced, while the notch in it is maintained. It is particularly important to elaborate the geometry of the small plateau since it is the anti-shock mechanism: explained as the two images below: 
  
![](https://user-images.githubusercontent.com/71226859/104640860-53c7d900-56a9-11eb-8a4e-a3076095c072.jpg)

While the impulse pin travels along its supplementary arc, the fork is not allowed to swing to the other side. This is ensured by the dart ("le dard" in French) and the circumferential of the small plateau. In the presence of the shock, the dart hits the circumferential of the small plateau and returns to its due position. When the impulse pin enters the fork, the notch in the small plateau allows the rotation of the fork. However, there is another critical moment that the notch frees the rotation of the fork before the impulse pin enters the fork. At this moment, the undesired rotation of the fork is prevented by the collision of the impulse pin with the corners of the fork ("les cornes" in French). Making the collision particularly elastic, the fork begins to vibrate after collision on the banking pin. This fake motion manifests the function of the dart as the animation below.

![](https://user-images.githubusercontent.com/71226859/104641221-c6d14f80-56a9-11eb-8062-fb61c4f75ebc.gif)

The mechanical watch counts the time by "beats", which is the half period of the oscillating motion of the balance wheel - hairspring assembly. The precision of the oscillation period is therefore of critical importance. As Roger Smith has coined [2], the movement of the oscillator should be detached, in other words, the perturbation of the pallet fork on the oscillation should be limited. The following plot of the angular position of the balance wheel demonstrates this important factor of success of the Swiss lever escapement: the sinuous curves retains its shape after the starting phase.

![](https://user-images.githubusercontent.com/71226859/104714950-20775f80-5726-11eb-8757-e3ff129ca238.jpg)

Rolex 3255 - friction and wear

The Chronergy escapement in the Rolex caliber 3255 raises the energy efficiency by 15%. It is an optimized Swiss lever escapement with 90% of the parts redesigned and including 14 patents. One of the inventions is that "the thickness of the pallet stones has been reduced by half while the contact surfaces of the escape wheel teeth have been doubled" [3], as the image below explains visually.

![](https://user-images.githubusercontent.com/71226859/104640631-03e91200-56a9-11eb-95af-b2a46933d2c7.jpg)

Although no explanation is released by the producer, this modification optimize the tribological performance of the escapement. The impulse phase is divided into two parts. In the first part, the edge of the tooth of the escape wheel pushes the pallet jewel; while in the second part, the surface of this tooth pushes the edge of the pallet jewel, as shown by the two images below [4]

![](https://user-images.githubusercontent.com/71226859/104708097-8ca19580-571d-11eb-95b9-b3d6cd3b9123.jpg)

Although the geometry details are not known clearly, it seems from the Rolex images that pallet jewel has a smaller angle with the tooth of the escape wheel. In this surface tension driven dynamic wetting process, this modification helps to maintains the lubricant on the sliding interface due to higher curvature. The image below shows clearly that the lubricant resides in the angular space between these two surfaces [5]. Since the escapement contributes the major portion of the friction losses in a mechanical watch [6], this improvement might explain the improvement of the energy efficiency. 

![](https://user-images.githubusercontent.com/71226859/104711427-a5ac4580-5721-11eb-86d6-f9dd8375e633.jpg)

Another possible advantage of this geometry modification lies in the abrasive wear of the tooth of the escape wheel. The pallet jewel has a higher hardness (Mohs scale 9) than nickel-phosphorous (VH800), the material of the escape wheel. In the first part of impulse phase the edge of the tooth is subjected to sliding friction and therefore to the abrasion by the pallet jewel. In the second part it is the entire surface of the tooth which slides. By reducing the first part, while prolonging the second one, the Chronergy escapement creates slower wear, and longer lifetime of the escape wheel.

The silicon escapements - vibration and esthetics

![](https://user-images.githubusercontent.com/71226859/104717979-7817ca00-572a-11eb-98c1-9670a8981796.jpg)

The images above exemplify the development of the silicon escapement. The fabrication technique DRIE (Deep reactive-ion etching) enables the creation of planar oscillators with complex and thin geometries. The Zenith Defy Inventor provides a typical example: by integrating multiple pendulum- and cantilever-like structures in a single silicon piece, this new escapement oscillates at 18 Hz, braking the monopoly position of the hairspring as a oscillator of the mechanical watch. Furthermore, its simpler construction and delicate geometry present a different era of esthetics for this mechanical device. 

In the spirit of the Zenith Defy Inventor three structures are drafted as an attempt to blend oscillation with esthetics, as the following images show. The silicon plate has a diameter of 30 mm, a thickness of 0.5 mm and the line structures have a width of 0.1 mm. The first structure is composed of straight and circular lines. The second structure takes the first one as a basis and introduces the shape of dolphin for the esthetic purpose. The third one is a symbolic representation of the Eiffel Tower. These three structures have their lowest natural frequencies at 49.1 Hz, 61.6 Hz and 85.2 Hz, and all of them in the direction perpendicular to the plane of the silicon plate. The red shadow shapes show the original positions of these structures, while the black shapes show the structures in vibration. The pseudo color shows the amplitude of vibration. Despite being incomplete, these primitive drafts infer two potential ways to combine esthetics with function: a functional part (a cantilever with an arc) combined with esthetic part (shape of dolphin); or a integrated artistic and functional geometry (simplified representation of the Eiffel Tower).

![](https://user-images.githubusercontent.com/71226859/104740905-c89e2000-5748-11eb-93cd-076258a0168e.jpg)

These concepts are incomplete by missing at least two critical functions. The first one is of course the connection with the escape wheel. The second is the anti-shock function, like the 6 pins in the oblong shape at the circumferential of the Zenith Defy Inventor. An further challenge of such design is partially technical, and partially philosophical: the high frequency. A high frequency enables high accuracy, but the perception of this utility is probably questionable for daily use, at least for non-professionals. High frequency also means high friction at the bearing of the escape wheel, which imposes a challenge on lubrication. As Roger Smith has enlightened in his lecture [7]: "smaller creature generally have faster heart rates, and shorter lifespan. The same correlation can be made with the fast speed watches which take lessons from the natural world." Between the accuracy and the service time interval, the balance of priority tends to tilt to the latter.

[1] https://grabcad.com/library/eta-6497-1-complete-watch-movement

[2] https://www.youtube.com/watch?v=nr9PDFAPj8c

[3] https://www.rolex.com/content/dam/rolexcom/products/collections/calibre-3255/e-brochures/02_Brochure_Calibre_3255_English.pdf

[4] https://www.youtube.com/watch?v=Wmk2mA6dg3o

[5] https://omegaforums.net/threads/basic-watchmaking-tips-oiling-part-4-the-escapement.87072/

[6] http://www.abbeyclock.com/oil.html

[7] https://www.youtube.com/watch?v=cAbJLCfVKJc&t=3352s



