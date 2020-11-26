# IoTraffic

![cover](https://github.com/elRaulito/Iotraffic-hackaton/blob/main/images/cover.png)

## Introduction

We are in 2020, and new edgy technologies are at the sight of everyone. This project wants to combine the benefits of a _DLT_ with the power of _AI_.
This project is not intended just as experiment, it could have a deep impact in the real world and improve the life of everyone.

As ecosystem for the AI it is used **Tensorflow**, if you are new to AI and machine learning there are tons of videos and papers that can help you to understand how it works, you don't need to fully understand AI to build and run this project.

**IOTA** _streams_ are used to pubbish data in the ledger and get them back, in this way we can simulate a cloud database. As for the AI you don't need to fully understand IOTA protocol to run this project. This wiki is intended as detailed guide to fully understand the vision of the project.

## The Problem

Have you ever been stuck in the traffic? Risking to miss your flight, that important appointment or something else?

**And sometimes this is just for a bad traffic light!**

The first electric traffic light was created in 1914, and technology behind it is almost the same. 
The timing of each traffic light is evaluated according to some estimates, but during the day the traffic is not the same therefore 
many times we get a red light even if there are no cars except us.
This causes traffic, stress and more pollution.

What happens if an accident occurs and there's nobody to call the ambulance? How can we save those lives?

Modern problems require modern solutions.

## The Solution 

Thanks to the development of technology we can use a neural network trained to recognize cars, animals, persons in order to count them in a frame coming from a camera.
This can be used to detect:

* road holes
* accidents
* traffic 
* crimes

[AICam](https://github.com/elRaulito/Iotraffic-hackaton/wiki/AICAM) is the first component of a **smart city**, a camera that thanks to AI is capable of detecting and store the traffic data collected in the Tangle of IOTA.

The second component is [IoTraffic](https://github.com/elRaulito/Iotraffic-hackaton/wiki/IOTRAFFIC), a hub capable of driving traffic light according to the number of cars in the streets and capable of calling an ambulance in case of accident. Iotraffic reads the data on the tangle and behaves according to them.

Finally an [autovelox](https://github.com/elRaulito/Iotraffic-hackaton/wiki/Autovelox) capable of detecting the speed of an object and posting the picture of the object to the tangle with the data of the speed.

Here a video that explains the concept and has a live demo at the end.

[![Preview](https://github.com/elRaulito/Iotraffic-hackaton/blob/main/images/preview.PNG)](https://youtu.be/_9_DN2_3QCk)

Fasten your seatbelts, let's code.

