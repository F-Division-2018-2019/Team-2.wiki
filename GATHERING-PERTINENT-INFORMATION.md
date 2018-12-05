# INTRODUCTION
The development of service robots became popular recently due to fact that the society needs robots to relax humans from tedious and dangerous jobs.With the help of the robot every process is getting easy.Despite the advances in robotics and its wide spreading applications interior wall painting has shared little in research activities. The painting chemicals can cause hazards to the human painters such as eye and respiratory system problems. Also the nature of painting procedure that requires repeated work and hand rising makes it boring,time and effort consuming. These factors motivate the development of an automated robotic painting system. When construction workers and robots are properly integrated in building tasks,the whole construction process can be better managed and savings in human labour and timing are obtained as a consequence.
# EXISTING SOLUTIONS FOR THE PROBLEM
# 1.TAMIR


  Waraszawsky and kahane developed a robot for interior finishing tasks named "TAMIR",and was used in four interior finishing tasks namely,

*  painting
* plastering
* tiling
* masonary

The robot has 6 DOF(degrees of freedom)with an average reach of 1.7m and end effector pay load of 30kg.It is mounted on 3 wheeled mobile robot which gives another 3 DOF.The platform moves between work stations and at each one it displays four stabilizing legs.The robot arm used is the s-700 model made by General Motors,of 500kg weight.[1]


# 2.SANDING AND PAINTING MACHINE
![](https://manufacturingstories.com/wp-content/uploads/2018/02/sequence.00_01_58_15.Still008.jpg)

fig-1.Sanding and Painting Robot[6]

This robot was deigned in California .This robot was meant to work right along side humans,delicately sanding and painting
Things like speaker cases or cabinets for medical devices which sounded a lot like a first step towards replacing the companies workers all together every one did indeed keep their jobs today,three of the machines from universal robots handle the brute sanding and painting, while humans handle most complicated tasks like assembly some of the workers even turned into robot technicians.This is called collaborative  robotics .[2]



# 3 SPRAY PAINTING MACHINE
![](https://www.researchgate.net/publication/258396513/figure/fig3/AS:320559842906128@1453438830268/a-The-part-of-generated-gun-path-of-the-workpiece-b-Robotic-spray-painting.png)

fig-2. Spray painting robot[7]

Spray painting machine works on electricity it is used to paint cars,small portion of walls the main body part is fixed on slider which allows movement for the machine.Many different colours of the sprays can be used.At a time a machine can spray more than one colour it has reduced the works of labours in many factories. 

# PARTS OF THE MACHINE

Following parts are required to construct the machine
Arduino Board -- http://bit.ly/2xt9MVk
L293D Motor Shield -- http://bit.ly/2H7vmy9
L293D Motor IC -- http://bit.ly/2J4N3jD
17 Stepper Motor -- http://bit.ly/2J0xqhf
Servo Motor -- http://bit.ly/2JfGtuj
GT2 Pulley 16 Teeth Set -- http://bit.ly/2H9DoXq
GT2 Rubber Belt (5M) -- http://bit.ly/2Lfc0tJ
DC Power Supply -- http://bit.ly/2sotn4i
Adapter Power Supply -- http://bit.ly/2syTLHA
Board Marker Pen -- https://goo.gl/vP6jkm
Jumper Wires -- http://bit.ly/2J6de9E
Lead Weight -- https://goo.gl/vP6jkm
Anet® A8 3D Printer -- http://bit.ly/2J18Ahn

* Frame stand
* Wheels
* DC Motor
* Battery
* Control unit
* IR sensor
* Solenoid valve
* Sprocket and chain
* Flow control valve
* Geared motor 
* Shaft
* clamps and bearings.[3]


# FUNCTIONS OF THE PARTS
  *  Frame: It is a base on which whole structure is mounted. The frame stand is steel welded in such a way that it can
            carry the entire robot with the control unit, battery an DC motor in the mobile platform and the IR sensor, 
            solenoid valve and the spray gun in the roller shaft. Square pipe are used for constructing frame.
* Wheels : It is a rotary device used for forward and backward motion of robot. It is made up of nylon.Four wheels are 
           attached to the frame stand in order to move the robot in directions specified. the movement of these wheels 
           are controlled by the dc motor rotation which is controlled by the micro controller. since it is obvious that 
           if either the movement of front or back wheels are controlled automatically the movement of the back wheels are 
           controlled sing the DC motor such that the movement of entire robot is controlled. 

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSvzVmrQI6Ax4vztjWnl0_Hy0AdOb4s56EXJmRNDNbnGGH_e28B)

fig-3. Wheels[8]

* Motor  : It is electric DC motor of 12V. DC motors are the part of electric motors using DC power as energy source. 
           These devices transform electrical energy into mechanical energy. The basic principle of dc motor is same as 
           electric motor in general, the magnetic interactions between the rotor and the stator that will generate the 
           spin. DC motors are widely used in speed and direction control because control of these motors are easier than 
           other motors. The motion of a C motors is controlled using a DC drive. DC drive changes the speed and direction 
           of the motion of the motor. It is used to drive gearbox. There are 2 motors used.

![](https://aws.robu.in/wp-content/uploads/2015/10/robu-2.jpg)

fig-4. Motor[9]

* IR sensor : IR(infrared) is th typical light source being used in thye sensor for robot to detect opaque object. in this nproject, no programmimg, controller and soldering are required. th basic principle of IR sensor is based on an IR emitter and IR recive. IR emitter will emit infrared continously whn powr is supplie to it. on the hand, the IR reciveer will be connected and prform the task of a voltage divider. IR reciever can be imagine as a transistor with its base currnt determine by the intensity of IR lighrt recieved.

![](https://c1.staticflickr.com/4/3703/10779491705_3bb256129c_b.jpg)

fig-5. IR sensor[10]

* Control unit : The controller unit is used to control the DC motors and the movement of spray gun fitter on the conveyor belt. Controller unit is provided with 12V signal and as soon as supply is ON. The controller sets to setting mode and the moving and painting distances are given as input to the controller. The controller controls the rotation of DC motor base on the distances given in order to control the wheel and the conveyor belt moves and the spray gun goes to ON condition and if the conveyor belt stops, the spray gun goes to OFF condition.It contains relays for the control of forward and backward movements of DC motors.

* Single Acting 3/2 Solenoid Valve
A solenoid is an electrical device tat converts electrical energy into straight line motion and force. These are also used to operate a mechanical operation which in turn operates the valve mechanism. Solenoids may be push or pull type. The push type solenoid is one in which the plunger is pushed when  the solenoid is energized electrically.The pull type solenoid is one in which the plunger is pulled when the solenoid is energized. The solenoid control valve is used to control the flow directions is called cut off valve or solenoid valve. This solenoid cut off valve is controlled by the electronic control unit.
![](https://c1.staticflickr.com/2/1450/25723838601_a215364f89_n.jpg)
fig-6. Solonoid valve[11]

* Gears: It is used for transmitting power and motion from one shaft to another shaft. worm and worm wheel is used for 
            reduction of speed.
![](https://c1.staticflickr.com/7/6082/6135487397_45860f7e4f_b.jpg)

fig-7. Gears[12]


* Shaft : It is rotating machine element which is used to transmit power from gear box to wheel.

![](https://c1.staticflickr.com/7/6096/6263786067_b314697bb0_b.jpg)

fig-8. Shaft[13]

* Bearing : It is a part of machine that allows one part rotate over another or move in contact with another part ith as 
           little friction as possible. Ball bearings are used.

![](https://www.publicdomainpictures.net/pictures/250000/velka/ball-bearing.jpg)

fig- 9. Bearing[14]

* Battery : In order to provide supply to the controller unit battery is used. Lead acid battery is used in this project. The lead acid battery is a rechargeable battery. Despite having a very low energy to weight ratio and a low energy to volume ratio their ability to supply high surge currents means that the cells maintain a relatively large power to weight ratio. These features along with their low cost make them attractive for use in motor vehicles to provide the high current required by automobiles starter motors.[5]

![](https://www.publicdomainpictures.net/pictures/200000/velka/nine-volt-battery.jpg)

fig-10.- Battery[15]

# Pulley:

 Pulley is a wheel with a groove along its edge for holding a rope. It is a simple machine that helps to change the direction and point of application of a pulling force. Pulleys are usually used in sets designed to reduce the amount of force needed to lift a load. The magnitude of the force is reduced,but must act through finger distance. Pulleys can be found in many different applications around us. Not only are they used for the obvious lifting of objects, such a away cranes, but they are also used in modern automobiles and airplanes. Pulleys are also essential for most machines in some form or other

![](https://images-na.ssl-images-amazon.com/images/I/415E3pOx6kL.jpg)

fig-11. Pulley[18]


# Direct Solutions

 Scribit : Created my MIT Professor Carlo Ratti. Scribit is a small "writing robot" that can draw images and text on any 
            vertical surface.It is a new wall hanging robot that is capable of drawing almost anything you can think of in a 
            selection of colours using right and erase pens.

 X-Y Plotter drawing robot : X Y Plotter is a robot that operates in two axes of motion ( x and y) in order to draw 
               continous vector grapics.

![](https://ksr-ugc.imgix.net/assets/021/263/441/36de0d70013ddf640977f7de4d1b155d_original.jpg?crop=faces&w=1552&h=873&fit=crop&v=1528217671&auto=format&q=92&s=c2bda342a3a6a31c97b44c977b2465ce)

fig-12. Scribit[16]

Maverick : MIST(Mobile intelligent spraying technology) recently unveiled a robot named Maverick that can seemingly slap the paint up on the walls in a professional fashion.Maverick is a fully functional autonomous wall painting robot fully equipped with all latest sensors and autonomous technologies. The robot uses mapping technology and a sort of elevator like neck to spray up and down walls.

![](https://cdn-images-1.medium.com/max/1600/1*zEBwcxEATjFUrHEj8WBCdA.png)

fig-13. maverick robot[17]


[5]

# DIY


* https://www.youtube.com/watch?v=w05EffLrX64,published-Published on Sep 15, 2015,
A final year mechanical engineering project, from the students of KLE Institute of Technology,Hubli,its a wall painting machine made up of spray gun. it is movable on a slider.This project helped us to design a wall painting robot.It gave us new creative ideas.
                                                                   
* www.alamy.com ,AUTOMATIC SENSOR BASED WALL PAINTING ROBOT ,AUTHORS-Vani Mukundan1, Mohamed Sirajudeen K I2, Nidhinsha3, Sheron B Joseph4 ,PUBLISHED- International Journal of Advances in Engineering & Scientific Research, Vol.4, Issue 1, Jan-2017, 

* importantevents24.com,spraying robot.A robot made of spray gun ,which can store many colours.this helped us in designing
our robot.

* www.wired.com,THE TALE OF THE PAINTING ROBOT THAT DIDN’T STEAL ANYONE’S JOB ,manufacturingstories.com,A robotic arm that paints and sands things never wanted to steal Eric Magallon’s job—it wanted him to keep it.This helped us to gain knowledge about wall painting robots and how they function.

* www.sciencedirect.com,AUTOMATIC WALL PAINTING ROBOT,AUTHORS-P.KEERTHANAA,K.JEEVITHA,V.NAVINA,G.INDIRA,S.JAYAMANI,PUBLISHED-international journal of innovative science


# COST ESTIMATION
|SLNO|NAME OF THE PART|COST|
|----|----------------|----|
|1|RC SYSTEM|800|
|2|WHEELS|150|
|3|BEARINGS|780|
|4|SHRAFT|50|
|5|PENS|100|
|6|DC MOTOR|250|
|7|CLAMPS|350|
|8|TRANSFORMER|350|
|9|BATTERY|500|
|10|OTHER EXPENSES|500|

# REFERENCES

[1]AUTOMATIC SENSOR BASED WALL PAINTING ROBOT ,AUTHORS-Vani Mukundan1, Mohamed Sirajudeen K I2, Nidhinsha3, Sheron B Joseph4 ,PUBLISHED- International Journal of Advances in Engineering & Scientific Research, Vol.4, Issue 1, Jan-2017, 

[2]THE TALE OF THE PAINTING ROBOT THAT DIDN’T STEAL ANYONE’S JOB ,manufacturingstories.com,A robotic arm that paints and sands things never wanted to steal Eric Magallon’s job—it wanted him to keep it.

[3] AUTOMATIC WALL PAINTING ROBOT,AUTHORS-P.KEERTHANAA,K.JEEVITHA,V.NAVINA,G.INDIRA,S.JAYAMANI,PUBLISHED-international journal of innovative science

[4]AUTOMATIC WALL PAINTING ROBOT,AUTHORS-P.KEERTHANAA,K.JEEVITHA,V.NAVINA,G.INDIRA,S.JAYAMANI,PUBLISHED-international journal of innovative science
 
[5]Autonomous Painting via MIST’s Maverick Robot,MIST (Mobile Intelligent Spraying Technologies),Scribit - Turn your wall into an interactive canvas

[6] https://manufacturingstories.com/wp-content/uploads/2018/02/sequence.00_01_58_15.Still008.jpg

[7]https://www.researchgate.net/publication/258396513/figure/fig3/AS:320559842906128@1453438830268/a-The-part-of-generated-gun-path-of-the-workpiece-b-Robotic-spray-painting.png)

[8] https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSvzVmrQI6Ax4vztjWnl0_Hy0AdOb4s56EXJmRNDNbnGGH_e28B)

[9] https://aws.robu.in/wp-content/uploads/2015/10/robu-2.jpg

[10] https://c1.staticflickr.com/4/3703/10779491705_3bb256129c_b.jpg)

[11]https://c1.staticflickr.com/2/1450/25723838601_a215364f89_n.jpg)

[12]https://c1.staticflickr.com/7/6082/6135487397_45860f7e4f_b.jpg)

[13]https://c1.staticflickr.com/7/6096/6263786067_b314697bb0_b.jpg)

[14]https://www.publicdomainpictures.net/pictures/250000/velka/ball-bearing.jpg)

[15]https://www.publicdomainpictures.net/pictures/200000/velka/nine-volt-battery.jpg)

[16]https://ksr-ugc.imgix.net/assets/021/263/441/36de0d70013ddf640977f7de4d1b155d_original.jpg?crop=faces&w=1552&h=873&fit=crop&v=1528217671&auto=format&q=92&s=c2bda342a3a6a31c97b44c977b2465ce)

[17]https://cdn-images-1.medium.com/max/1600/1*zEBwcxEATjFUrHEj8WBCdA.png)

[18]https://images-na.ssl-images-amazon.com/images/I/415E3pOx6kL.jpg
