## About me

I am a Computer Science graduate who achieved a Bachelors in December of 2020. I have an interest in firmware and embedded software development.

In the past several years I've been working in the embedded software sphere and always eager to learn more new technologies.

## Personal Projects

I sort these from newest to oldest. Feel free to drop by my linkedin to see what projects I have done professionally.

I've also done a good amount of tiny projects during my time in college and university, feel free to ask about those if desired.

### kiss-light hub 2.0

**IN PROCESS** (ask for the source) - Successor to the original hub. The idea behind this version is to still utilize mqtt, but make the application more RESTful and use HTTP as the protocol to change tasmota device states.
Another huge change, is this project will use automake to make it easier to integrate in a yocto/buildroot/OpenWRT environment. The driving force behind this updated version is now I have an entire house to automate and I need something that I can easily expand upon later. Sure I could use something like home-assistant but I love me a challenge firstly, and secondly I want this to be something that can run on basically anything that can run Linux.
Since this will be used to automate an entire house, this project can now connect up to 50 different mqtt brokers (can be compiled for more), and makes full use of RESTful APIs as predicted.
One fun aspect is this project can be developed on a linux system, or even a MacOS system as I can build a workable copy on my macbook pro, but being written in C, it is meant to be somewhat portable.

### kiss-light hub

[repository](https://gitlab.com/kiss-light-project/Kiss-Light_Hub) - Successor to the server, it takes a more modern approach to home automation utilizing mqtt to communicate with wifi-connected devices that utilize the [tasmota firmware](https://tasmota.github.io/docs/). This hub also uses the kiss-light protocol, though it is slightly adapted for this server and error codes are now documented in the README. The primary aim for this server is to be fairly portable, and also have the ability to run on something as tiny as an Onion Omega2 or as big as a rackmount server. To Acheive that, the server itself is written in C, with the included client being written in Golang. To make this server ideal for embedded devices, this program will only use the amount of memory it allocates from the initialization stage, and no more. V0.2 is currently deployed on a Raspberry Pi 4, and on an OpenWRT-enabled Linksys WRT1900ACS router. For V0.2 there is now an [app](https://gitlab.com/kiss-light-project/kiss-light_app.git) that can be used with it, though the app only supports toggling outlets.

### kiss-light server

[repository](https://gitlab.com/keebenthusiast/kiss-light) - The original kiss-light project, it utilized the gpio of a typical Raspberry Pi with 40 pins connected to an RF transmitter and Receiver. This project also introduced the kiss-light protocol, an http-inspired protocol which is used to change the saved device's states, add a new device or remove a current device, and list devices currently stored on the server. The v0.5 release replaced the wiringPi libraries with pigpio as wiringPi became [deprecated](http://wiringpi.com/wiringpi-deprecated/), and is usable if desired. This project was also utilized in my senior project with 5 others where we made an app to communicate with the server.

## Contact

[mail](mailto:cakmf68@outlook.com) | [linkedin](https://www.linkedin.com/in/christian-kissinger-09703b1b4/) | [github](https://github.com/keebenthusiast) | [gitlab](https://gitlab.com/keebenthusiast)
