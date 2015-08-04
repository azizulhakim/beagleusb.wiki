**beagleusb:** A linux kernel module for BeagleBone black allowing an android device to be used as USB display, speaker and input(mouse/keyboard) device. This single driver actually integrates the function of three different drivers - framebuffer driver, sound card driver and a usb mouse & keyboard driver. Android device uses [AOA Protocol](https://source.android.com/accessories/protocol.html) for USB communication.

The driver functions are decoupled in different files([mouse/keyboard](https://github.com/azizulhakim/beagleusb/blob/master/input.c), [frame buffer](https://github.com/azizulhakim/beagleusb/blob/master/beagle-video.c), [audio](https://github.com/azizulhakim/beagleusb/blob/master/beagle-audio.c)) based on their functions and it is possible to disable any of the drivers at compile time using [features header](https://github.com/azizulhakim/beagleusb/blob/master/features.h). Detailed information included in the docs folder.

I'll add a short description of each module in following sections.

**USB Keyboard/Mouse Driver Data Format:** 8 bits used for data representation of each input events. Input events might be of two different types - CONTROL & MOUSE/KEYBOARD

MOUSE/KEYBOARD Events are for all events related to mouse and keyboard input.
CONTROL events are for all events not related to mouse or keyboard. This is included to support future improvements of the driver. One example might be change video resolution on runtime.

The input events data format goes below:
 --------------------------------------------------------------------------------
| TYPE | MOUSE_BTN or CTRL_TYPE | MOUSE_X | MOUSE_Y | NIL | META_KEY | NIL | KEY |
 --------------------------------------------------------------------------------

**TYPE** =  CONTROL (0x03)
            MOUSE/KEYBOARD (anything except 0x03)


**Control:**
	CTRL_TYPE:	Control Event type. Right now only DROP_FRAME control is supported which allows user to drop frames to speed up video viewing experience. 
	DROP_FRAME:	0x02


**Mouse/Keyboard:**

	MOUSE_BTN: Holds mouse button events masked in 8 bits.
				
			BTN_LEFT : 0x01
			BTN_RIGHT: 0x02

	MOUSE_X: Mouse pointer horizontal movement
	MOUSE_Y: Mouse pointer vertical movement

	
	META_KEY: Holds keyboard metakeys masked in 8 bits
			SHIFT:	0x01
			ALT:	0x02
			CTRL:	0x04
			DEL:	0x08
			TAB:	0x10


	KEY:	Keyboard Character


### Audio Driver
The audio driver is developed based on ALSA API. Our driver supports audio stream at a rate of 16KHz. Since bandwidth is an issue for our USB, so I tested with different rate and finally decided to use 16KHz as its gives acceptable sound quality and at the same time reduce pressure on limited bandwidth. 

ALSA sound buffer is a ring buffer which consists of multiple **period**. All data transfer or buffer pointer update is done at the unit of **period**.

	1 period = 8 frames
	1 frames = 2 samples (STEREO)
			1 sample (MONO)

	1 sample = 2 bytes

In our driver we used **MONO** for the sake of bandwidth.


### Video Driver
Our framebuffer driver works at a fixed resolution of **1024x786**. It works on the concept of page fault. Whenever there is a page fault, the driver finds all the dirty pages and transfer them over USB connection.

One problem with **BeagleBone** is limited **RAM** and **CACHE** memory which causes a lot of page fault forcing us to transfer a lot of data over USB connection. The data transfer rate of the BeagleBone is around 3.5Mbps which is good enough. But due to huge amount of data the video is lagged behind in spite of enough bandwidth. An example is, it takes around 25 second to transfer all the data of a 7 second video, so we see the 7 sec video running for 25 second which is not good from users point of view. So we had to compromise the frame rate with bandwidth. We introduced lazy update method. Instead of sending all the new frames, we try to send most recent frames. This way we have the accurate timing of the play time.