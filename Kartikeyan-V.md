Kartikeyan V

#  Work done for the period 14/6/16 to 18/6/16:
 
 1. Read basics about ARM.
 2. Familiarized myself with arm programming for firebird V.
 3. Ran some programs like buzzerbeep, motions, lcd and created the multitasking code for the same.
 4. Started with RTOS.
 5. Read some manuals for RTOS.
 6. Watched videos for RTOS programming.   
 7. Wrote a RTOS code for firebird but having some issues in flashing it to the firebird which is yet to be solved.
 8. Created a document on RTOS and its basics that is already uploaded.

# WORK DONE FOR THE PERIOD 19/6/16 to 6/7/16:  
 1. Implemented Multitasking using RTOS and ran three tasks like a counter, forward motion and buzzer beep.
 1. Implemented binary semaphore and mutex semaphore.
 1. Tried to implement dinning philosopher problem but it was not entering certain loops.
 1. Achieved dinning philospher problem along with my group mate.
 1. Implemented queue and achieved inter-process communication.
 1. Implemented context switching on firebird using rtos. Used LCD to show that because it was clearly visible on that.
 1. Started to work on the android application development to interface smartphone with firebird v.
 1. Saw some tutorials on android app development and installed the sdk's and the android studio.
 1. Stopped the app development and started to see about about adaptive cruise control using firebrd v.
 1. Found out that vga camera and SD interfacing is also possible.
 1. Partly finished documentation on multitasking will be uploading it soon.

#Date : 7/7/2016
1. Studied about SPI programming in ARM.
1. Tried to understand the SPI communication in firebird V and how it is connected.
1. Wrote code to receive the sensor data from the slave but nothing is being received.Also not both the slaves ar connected to master. There is UART communication between the two slaves and only 1 slave is connected to master using SPI1. So we have to data from both the slaves and give it to master.We are working on it now.
   
# Date:11/7/16
1. Wrote code for SPI and checked the transmitter and receiver FIFO. Tx FIFO transmitted the data which was the channel number of the ADC pin.
1. Didn't Receive any data onn RxFIFO.
1. End of the day achieved SPI and received the data from slave. 

# Date:12/7/16
1. Got the slave readings and displayed it on LCD.
1. Partially wrote the code for Adaptive cruise control without RTOS using 8 IR sensors.
1. The two IR's connected to the master are not giving proper readings hence planning on using sharp there. 

# Date:13/7/16 & 14/7/16
1. Wrote a collision avoidance code using all the 8 sensors for both normal and RTOS to show the difference.
1. The bot using C code doesn't move but the bot using RTOS moves around freely and avoids the obstacles most of the time.
1. There is a problem, sometimes the bot collides because of the blindspot in the sharp sensors.
1. Tried to use IR sensors but the IR's are not giving output as required.
1. Trying to tune the sensors, so that it can totally avoid all obstacles. 

# Date: 15/7/16 to 17/7/16
1. Made the collision avoidance robot and tuned the sensors.
1. Still collides sometimes if it enters blind spot of the sharp sensors.
1. Read about python GUI for reading the data from the serial as my partner is working with the state collector.
1. Made documentation on Basics of RTOS and Multitasking and uploaded it on GIT.
1. Started documentation on queue and context switching.

# Date: 18/7/16 to 20/7/16
1. Finished documentation on queue and context switching.
1. Wrote project report
1. Designed state transition diagram and inserted images in report for better understanding.
1. Tried to understand the fi-pi code.
1. Tuned the collision avoidance project to reduce collision.
1. Test run shows that the bot collides once or twice in 1 min 30 secs.
1. Difference between the collision avoidance using embedded c and RTOS is visible.   