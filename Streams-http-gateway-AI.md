If you want more detailed informations regarding streams-http-gateway, check the official page [here](https://github.com/iot2tangle/Streams-http-gateway).

After installing and running streams, there will be a port, 8080 by default listening for messages.
These messages will be posted on the tangle and will be available [here](https://explorer.iot2tangle.io/) with the channel id.

ESP-32 will not send messages directly to streams, why?
Keepy will be used as buffer, in this way it will be easy to access to messages reading just the last one instead of filtering all the data in the channel.

AIcam will not read any message on the tangle but using keepy will make the work easier for IoTraffic. 