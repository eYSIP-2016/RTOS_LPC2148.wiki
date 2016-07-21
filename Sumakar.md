week 1 update

* Installed keil and flash magic.

* Read "A practical guide to FreeRTOS" by Richard Barry.

* Tested the motion, LCD and BUZZER of the BOT.

* Saw lecture on youtube https://www.youtube.com/watch?v=SLm9zJ4jmE8 about porting FreeRTOS to keil.

* Tried running the demo code in keil(by creating new project):**Failed** 

* Prepared a Doument explaining the basic of semaphore,Deadlock,livelock,Mutex.

week 2
* Implemented Binary semaphore,Mutex and counting semaphore(Dining philosopher)
* Problem in serial communication when many bytes are sent(more than 16)

Week 3
* Implemented MailBox(through Task notification ) and queue.
* Uploaded Documentation on Semaphore

week 4

*  4/7/16  :started researching/reading about rpi and python
*  5/7/16  : * Rpi idea withheld,started working for adaptive cruise control
           * found SD card can be Interfaced with the BOT.
*  6/7/16  : Trying to understand user mannual for SPI interface.,tried to find and understand sample codes for SPI                                           interfaace,understood the logic .
*  7/7/16  : 
           *  Trying SPI1 communication between LPC2148 and atmega 8.
           *  No codes available which explain how the firmware inside atmega 8(slave 1 and slave 2) is working.
*  8/7/16  :
            *  Trying for SPI1 communication.
            *  Started working on cruise control using available sensors(directly connected to LPC2148).
*  9/7/16  : 
            *  Wrote code for SPI1 communication.
            *  Checked the O/P of SCK1(From left expansion slot) on CRO => no clock observed.
            *  Code is stuck on checking if all data has been transmitted.  
WEEK 5
*  11/7/16 :* Found SPI code,obtained values of IR,need to check for other sensors values  and correct them.
*  12/7/16 :* All sensors producing readings.
           * Wrote a state collector code which sends a string of hex values which denote sensor readings.
           * Made sample code to display sensor values on LCD.
*  13/7/16:
         * Made basic adaptive cruise control using RTOS(i.e using Front sharp and 2 IR).
         * Facing problem in using position encoders.
*  14/7/16:
         * Made cruize control using 5 IR's and 1 sharp.
         * Trying alternative methods for getting data from position encoders.
* 15/7/16 : 
         Working on
         * Documentation .
         * Adaptive cruize control .
* 16/7/16:* Wrote a script file in python to 
           1. Read data from a pre-decided serial port
           2. Convert received hex values to int
           3. Write them in a text file.
          * unable to use infinite loop to read data

Week 6
* 18/7/16 : * Working on documentation.
            * Added task notification part to the documentation of semaphore

* 19/7/16 : * Combined report in form of book uploaded,requested ma'am for review.
            * Found IP of RPI and setup it on MobaXterm.  

* 20/7/16 : * Working on report and proper commenting of code.
            * Used atmega 2560's fi-py code to make one for LPC2148.
            * Tried to commnicate serially with the bot by sending corresponding ascii values. 
* 21/7/16 : * We completed and submitted "Book" on rtos.
            * Tried to run python scipt on windows machine and was unable to rectify errors.
            * ran the script in a virtual box and realised that the code was written for USB communication and since      LPC2148 only communicates serially.