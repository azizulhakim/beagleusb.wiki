Welcome to the beagleusb wiki!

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