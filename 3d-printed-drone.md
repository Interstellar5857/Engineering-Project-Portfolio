**<ins>3D-Printed Drone:</ins>**

**Objective**

The objective of this project is to design and build a drone composed of a 3D-printed frame and custom arduino-based flight computer under a total cost of 200 dollars.The drone should be able to fly for 6-8 minutes on a single charge, possess self-leveling capabilities, and a frame capable of withstanding repeated flight and landing loads.. The intended purpose of the project is to serve as a testbed to learn CAD modeling and electronics design as a precursor to future technical projects.

**Contribution**

My contribution to the project was designing the main chassis as well as the arduino-based flight computer that served as an interface between the ESC, battery, and RC receiver. I am also in charge of writing some of the C++ code that will allow the onboard Arduino Nano to control the motors’ PWM signals based on user inputs, which my team member and I have started work on.

**Engineering Process/ Design Decisions**

The first component of the drone I contributed to was creating a compact PCB that would power an Arduino Nano, receive signals from an RC receiver, measure the 6S battery’s voltage, take inputs from gyroscopic and pressure sensors, and send PWM signals to the 4 in 1 ESC to control the drone motors. I decided to use KiCAD to design the PCB, and started work by searching for tutorials that covered both schematic, component footprint, and tracing design. The Joop Brokking website ([<ins>Brokking.net - My personal project page.</ins>](http://brokking.net/)) was used as a starting point for the electronics package, and many of the components implemented on the PCB were derived from it. However, a few key differences in our project required some modifications to the schematic. One of them was the method of powering the arduino - as we decided on using a 4 in 1 ESC instead of 4 separate modules to lower the system’s mass and make the project more cost-efficient, a buck converter was required to step down the voltage to 5V, which runs in parallel with a battery voltage divider circuit that pulls from the full 22V load. The voltage divider was based off of Brokking’s design, and stepped the voltage down to a measurable level to determine battery level as the raw voltage output decreased (using analog pins). The sensor and RC receiver inputs are commected are routed to digital pins, while 4 other digital pins are routed to the PWM ouputs. To make the PWM pin connections more convenient during assembly, they were placed at each of the 4 corners of the PCB.

Flight Computer Schematic and PCB (KiCAD):

<img src="images/3d-printed-drone-01.png" alt="3d printed drone — image 1" width="429">

<img src="images/3d-printed-drone-02.png" alt="3d printed drone — image 2" width="444">

I also helped design the main chassis of the drone, which I decided to divide into 3 distinct levels. The first level serves as a mount for the ESC, as this is the level on which the drone arms (and motor leads) are placed as well. 4 groves are included with screw holes to serve as ‘seats’ for the 4 arms, which facilitates assembly. The dimensions of the grooves are ~0.5mm greater than the bases of the arms to factor in 3D-printing manufacturing tolerances, ensuring that rough edges and imperfections do not compromise the assembly process. The mid-level in the assembly houses the flight computer directly above the ESC. Both levels feature patterned holes for airflow, helping cool both components (as online research revealed that heating could become a problem during extended flights). The top level features a battery mount that attaches to the bottom level through screws that run along the standoffs of the motor arms.

NX CAD Model:

<img src="images/Screenshot 2026-12-21 164650.png" alt="3d printed drone — image 1" width="429">

**Results (In Progress):**

Currently, there have been some issues with soldering some of the electronics together, but this will be resolved within the next few days. The main structural assembly of the drone is mostly complete (CAD design and 3D printing were completed ahead of time). Most of the wiring has been completed; interfaces between the motors, ESC, and flight computer are largely complete, and it is the main flight computer → Arduino Nano interface that is being fixed.

Drone Image:

<img src="images/Screenshot 2026-12-21 140156.png" alt="3d printed drone — image 2" width="444">

**Next Steps**

The next steps for the project include programming the guidance system and ensuring that it can fly reliably over many cycles. As the drone does not currently serve any main function (testbed), future iterations of these drones will utilize similar flight computers and software to perform tasks, further improving my subject matter knowledge.
