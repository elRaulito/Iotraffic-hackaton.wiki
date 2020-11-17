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

## How to make a request?

You can select any image you want to test, encode it in base64 with tools like [this](https://base64.guru/converter/encode/image) Make the request using any device or Postman.

```
curl --location --request POST 'http://<YOUR_DEVICE_IP>:3000/image' \
--header 'Content-Type: application/json' \
--data-raw '{
    "image": "/9j/4AAQSkZJRgABAQE...this string will be the image encoded in base64 in plain text..
it will be pretty long but dont' worry esp32 will deal with it...VJtdRsYd7i2q8AOgwA1/85//2Q=="
}'

```