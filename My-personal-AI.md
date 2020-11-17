At the beginning of this project the object detection system that was used was [Google Cloud Vision](https://cloud.google.com/vision/).
This is a powerful AI system that can detect objects, give labels to the images and much more. Unfortunately it's a pay to use API and therefore in projects like this could be a limit in the prototype stage.

Google cloud vision was tested and working 100% with this project.

In order to allow to everyone to play with AI it was used a **Tensorflow** model, called _coco-ssd_, this model is more limited than google one but for this project it suits perfect.
Capable of detecting more than 80 objects like cars, dogs, cats, persons and bicycle.

The package used for using tensorflow in js is **@tensorflow/tfjs**, it is possible to speed up the speed of computation using **@tensorflow/tfjs-node** that exploits CPU, if your server has a good GPU you wan also try changing to **@tensorflow/tfjs-node-gpu**

## How to install it?

download the folder project 

`git clone https://github.com/elRaulito/Iotraffic-hackaton.git`

Inside MyPersonalAI folder run the command

`npm install`

and run the .js AI with the command 

`node index.js`

The server is started listening on http://localhost:3000