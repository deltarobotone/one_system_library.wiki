This is a step by step introduction how to install the library at your arduino development environment (IDE).

We recommend the arduino IDE to use the One system library. This popular development environment supports you to build your own application for Delta-Robot One. An option is to use microsoft visual studio with the additional package visual micro.

This page gives you an introduction to use Delta-Robot One with arduino IDE.

## Install arduino IDE

If you don't have the arduino IDE installed on your system you have to do this first.
Visit the arduino homepage [(https://www.arduino.cc/)](https://www.arduino.cc/) navigate to downloads. 

Download and install the newest version of the IDE on your system. 

Direckt link: [https://www.arduino.cc/en/Main/Software](https://www.arduino.cc/en/Main/Software)

Start the arduino IDE...

## Installing of the One system library with library manager

There are two ways to get the system library. We recommend to use the library manager of the arduino IDE. This option is coming soon until the Arduino-Team adds this library to the offical library manager. Requested...

## Installing of the One system library manually

The second option ist to geet the library manually from the Github homepage.

### Step 1: Get the One system library

Visit [https://github.com/deltarobotone/one_system_library](https://github.com/deltarobotone/one_system_library) and download the ZIP file from this open source repository.

[<img src="https://github.com/deltarobotone/image_database/blob/master/screenshots/screenshots%20(2).png" width="300">](https://raw.githubusercontent.com/deltarobotone/image_database/master/screenshots/screenshots%20(2).png)

### Step 2: Install the One system library

***Arduino IDE -> File -> Sketch -> Include Library -> Add .ZIP Library...***

[<img src="https://github.com/deltarobotone/image_database/blob/master/screenshots/screenshots%20(3).png" width="400">](https://raw.githubusercontent.com/deltarobotone/image_database/master/screenshots/screenshots%20(3).png)

***Navigate to your download folder -> select one_system_library.zip -> open file***

[<img src="https://github.com/deltarobotone/image_database/blob/master/screenshots/screenshots%20(4).png" width="500">](https://raw.githubusercontent.com/deltarobotone/image_database/master/screenshots/screenshots%20(4).png)

## Start with the full system demo

We recomend the full system demo as the fist project for your robot. With this example it is possible to find out how the robot works. 

***Arduino IDE -> File -> Examples -> OneSystemLibrary -> FullSystemDemo***

[<img src="https://github.com/deltarobotone/image_database/blob/master/screenshots/screenshots%20(7).png" width="400">](https://raw.githubusercontent.com/deltarobotone/image_database/master/screenshots/screenshots%20(7).png)

The basic version of this robot use the Arduin/Genuino UNO.

***Arduino IDE -> Tools -> Board -> Arduino/Genuino UNO***

[<img src="https://github.com/deltarobotone/image_database/blob/master/screenshots/screenshots%20(8).png" width="400">](https://raw.githubusercontent.com/deltarobotone/image_database/master/screenshots/screenshots%20(8).png)

### Attention: Please use the Powerplug of the circuit board! Don't use the Powerplug of arduino board!

***Connect the one circuit board to the power supply (5V/4A).***<br>
***Connect the arduino with your pc system using the USB connector.***

[<img src="https://github.com/deltarobotone/image_database/blob/master/servo_assembly/servo_assembly%20(5).PNG" width="400">](https://raw.githubusercontent.com/deltarobotone/image_database/master/servo_assembly/servo_assembly%20(5).PNG)

***Take the USB MODE switch in "Prog" position<br>***

[<img src="https://github.com/deltarobotone/image_database/blob/master/drawings/drawings%20(18).PNG" width="150">](https://raw.githubusercontent.com/deltarobotone/image_database/master/drawings/drawings%20(18).PNG)

Attention: If the switch is in "Ctrl" position it is not possible to load any sketch to the system.
"Ctrl" position has to be set for external communication with other system not for uploading sketches!

***Choose the port of the pc to arduino connection***

ToDo

***Upload the expample***

[<img src="https://github.com/deltarobotone/image_database/blob/master/screenshots/screenshots%20(9).png" width="300">](https://raw.githubusercontent.com/deltarobotone/image_database/master/screenshots/screenshots%20(9).png)

## Explore the examples

ToD

## Start a project from scratch

If you have some experience with the library examples maybe you want to write your own software for Delta-Robot One using the library. So you can start your project from scratch with only one step.

***Arduino IDE -> File -> Sketch -> Include Library -> Contibuted libraries -> OneSystemLibrary***

[<img src="https://github.com/deltarobotone/image_database/blob/master/screenshots/screenshots%20(5).png" width="400">](https://raw.githubusercontent.com/deltarobotone/image_database/master/screenshots/screenshots%20(5).png)

***Now the library header is included...***

[<img src="https://github.com/deltarobotone/image_database/blob/master/screenshots/screenshots%20(6).png" width="400">](https://raw.githubusercontent.com/deltarobotone/image_database/master/screenshots/screenshots%20(6).png)

# Be a part of the community!

If you have a great time with Delta-Robot One and you have own ideas, improvements,                                  extensions, applications, etc. you are invited to become a developer at this project!
The project is open source and available on Github. You can use your account (or create one) to be a part of the community.

[>>deltarobotone<<](https://github.com/deltarobotone)

Start new projects, share them and create the world around this robot!

[>>projects<<](https://github.com/deltarobotone/projects)

The robot communicates in a very simple way. Building applications for this robot on other systems is quite easy with this protocol.

[>>one easy protocol<<](https://github.com/deltarobotone/one_easy_protocol)

Share your experience, designs, etc. and follow us on Instagram.

[#deltarobotone](https://www.instagram.com/deltarobotone/)
