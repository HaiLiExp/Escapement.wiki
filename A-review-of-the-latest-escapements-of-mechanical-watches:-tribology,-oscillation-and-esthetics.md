Swiss lever escapement - self starting, anti-shock and "detached"

The Swiss lever escapement is the most widely used escapement for mechanical watches. It is composed of an escape wheel, a lever, a balance wheel and a hairspring. The balance wheel has a small plateau with a notch, and a impulse pin made of ruby. The following animation illustrates the motion of the Swiss lever escapement. The hairspring is not simulated, instead, it is modeled as a torsional torque linearly dependent on the deviation angle from the equilibrium position. The spring constant is chosen as 0.00001 only to have a convenient oscillation period for animation purpose. The damping coefficient is chosen to be 0.0000001, also for the convenience of animation. The material of the balance wheel is beryllium.

![](https://user-images.githubusercontent.com/71226859/104595654-2f510a00-5673-11eb-8bbc-ab4b345d008d.gif)

The first impression would be, the Swiss lever escapement is self starting. The initial angular position of the balance wheel is set to be 90°, and the equilibrium position of the balance wheel is set on the line connecting the rotating axis of the balance wheel and that of the lever. The escape wheel applies a series of torque pulses to the balance wheel during the impulse phase when the tooth of the escape wheel pushes the pallet jewel and the pallet fork pushes the impulse pin on the balance wheel. Kinetic energy is accumulated in the balance wheel, and its amplitude of oscillation increases. Asymptotically, the amplitude reaches its equilibrium value when the energy consumption (by damping of hairspring and friction in the jewel bearing) rises to the level of the input energy. The torque on the balance wheel is set to 0.005 N.mm. Together with the damping coefficient of the hairspring, the stable amplitude of oscillation is determined to be roughly 150°. This value is notably smaller than a real watch, which ranges from 220° to 300°. This self-starting function has a prerequisite, the friction forces (between the pallet jewel and the tooth of escape wheel as well as in the bearings of lever and the balance wheel) do not stop the rotation of the lever completely. In this simulation the friction is completely neglected.

The geometry of this escapement is taken from gracad [1]. The original geometry cannot be used directly due to interferences between the small plateau on the balance wheel and the fork on the lever. The diameter of the small plateau is reduced, while the notch in it is maintained. It is particularly important to elaborate the geometry of the small plateau since it is the anti-shock mechanism: explained as the two images below: 
  
![](https://user-images.githubusercontent.com/71226859/104640860-53c7d900-56a9-11eb-8a4e-a3076095c072.jpg)

While the impulse pin travels along its supplementary arc, the fork is not allowed to swing to the other side. This is ensured by the dart ("le dard" in French) and the circumferential of the small plateau. In the presence of the shock, the dart hits the circumferential of the small plateau and returns to its due position. When the impulse pin enters the fork, the notch in the small plateau allows the rotation of the fork. However, there is another critical moment that the notch frees the rotation of the fork before the impulse pin enters the fork. At this moment, the undesired rotation of the fork is prevented by the collision of the impulse pin with the corners of the fork ("les cornes" in French). Making the collision particularly elastic, the fork begins to vibrate after collision on the banking pin. This fake motion manifests the function of the dart as the animation below.

![](https://user-images.githubusercontent.com/71226859/104641221-c6d14f80-56a9-11eb-8062-fb61c4f75ebc.gif)

The mechanical watch counts the time by "beats", which is the half period of the oscillating motion of the balance wheel - hairspring assembly. The precision of the oscillation period of the balance wheel - hairspring assembly is therefore of critical importance. As Roger Smith has coined [2], the movement of the oscillator should be detached, in other words, the perturbation of the pallet fork on the oscillation should be limited. The following plot of the angular position of the balance wheel demonstrates this important factor of success of the Swiss lever escapement: the sinuous curves retains its principle shape with small perturbation at the peaks. For a real watch is limited to the peaks of the sinuous curves.

![](https://user-images.githubusercontent.com/71226859/104643079-1add3380-56ac-11eb-993c-5c5fe307aa23.jpg)

Rolex 3255 - friction and wear

The Chronergy escapement in the Rolex caliber 3255 raises the energy efficiency by 15%. It is an optimized Swiss lever escapement with 90% of the parts redesigned and including 14 patents. One of the specialties is that "the thickness of the pallet stones has been reduced by half while the contact surfaces of the escape wheel teeth have been doubled" [3], as the image below explains visually.

![](https://user-images.githubusercontent.com/71226859/104640631-03e91200-56a9-11eb-95af-b2a46933d2c7.jpg)


[1] https://grabcad.com/library/eta-6497-1-complete-watch-movement

[2] https://www.youtube.com/watch?v=nr9PDFAPj8c

[3] https://www.rolex.com/content/dam/rolexcom/products/collections/calibre-3255/e-brochures/02_Brochure_Calibre_3255_English.pdf


The silicon escapements

