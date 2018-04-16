Welcome to the furry-spork wiki!

We need to get our code set up and running for the BNO055 breakout board.

One of the first things we need to identify is which mode is going to be the best fit for the data that we are going to need. Page 20 of https://cdn-shop.adafruit.com/datasheets/BST_BNO055_DS000_12.pdf has a description of the different sensors that are used for each mode.

Unless someone has some alternative I believe that running the board in the NDOF Fusion Output mode will be our best option. NDOF and IMU have the highest output data rates at 100Hz. The NDOF does use more sensors which means we will probably have more data to process, which could slow down our program a bit. I think we will start with the NDOF and if we decide that it is overkill we can experiment with the IMU.

As you guys do research about any of the electronics that will be used in our system please update the wiki so everyone can see. Thanks --Jacob





