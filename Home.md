Welcome to the furry-spork wiki!

We need to get our code set up and running for the BNO055 breakout board.

One of the first things we need to identify is which mode is going to be the best fit for the data that we are going to need. Page 20 of https://cdn-shop.adafruit.com/datasheets/BST_BNO055_DS000_12.pdf has a description of the different sensors that are used for each mode.

I think we will probably end up using AMG mode or one of the fusion modes. NOTE: The fusion modes only provide the coordinates in Quaternion or Euler coordinates.
     **Edit to above: The IMU(Inertial Measurement Unit) and NDOF does have the highest output data rate so this 
     seems like a viable option**

As you guys do research about any of the electronics that will be used in our system please update the wiki so everyone can see. Thanks --Jacob





