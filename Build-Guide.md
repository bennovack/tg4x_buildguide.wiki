1. Credits
   
 Original build guide from Mythosmann
 
   Board from Mythosmann
 
   Microdox by Waffle

   Kit built/sold by Boardsource

1. parts
    
1. top/bottom
   
   This board is labelled very similarly on both sides, so it can be easy to mix up the top and bottom and solder parts on the wrong side. It can be a good idea to take some masking tape and label one side with it.
   
   The front is the side that says "Designed by Mythosmann" in the center of the bottom row. 
     
2. Diodes
 
    Diodes have polarity which means it does matter which way you install them. The side with the black bar is called the *cathode* and it goes in the square hole. The other end (the _anode_) goes in the round hole. There's one diode for each switch. A soldering iron temperature of about 350 C is recommended for most through-hole components.
    
    1. Bend diode legs backwards so they'll line up with the holes.     
    
    2. Insert diodes into back of PCB and bend outwards from the front to keep them in place. 

    3. Solder each end of the diodes from the front of the PCB.

    4. Use flush cutters to trim the legs of the diodes. Keep these legs as you may want to use them as pins if you choose to socket your controller.

    5. I like to do the diodes in rows of 5. i.e. insert 5, solder, trim the legs, repeat for the rest of the rows.
    
3. Controller headers
    Your controller might be a Pro Micro or an Elite-C depending on which you chose. Installing headers for them is the same.
     
    Put the _long_ end of the headers through the bottom of the board. I suggest sliding the controller onto the pins to keep them nice and straight for the soldering. If you do this, do NOT solder the controller itself on yet.
    
    Flip the board over and solder each of the header pins on the front of the board. Triple-check for bridges between pins as you go; errors are realy easy here and it'll be much easier to fix them as you go rather than soldering down every pin and then checking for problems.
    
    One at a time, clip the long ends of the pins that poke out of the front of the board with your flush cutters. _Be Careful_ as you do this - the pins will fly out at high speed and can cause serious eye damage.
    
    To minimize this danger, you have two good options: 
    * Cover the pins with your hand while you clip them;
    * Use masking or painter's tape to cover each row of header pins, then clip them one by one. This is my own preference.
    
    Either way, eye protection is never a bad idea.
    
    IMPORTANT: Do not solder down the controller itself yet. That will be one of the last things you do. Soldering it prematurely will make it impossible to complete the build and desoldering it is difficult.

    
4. LEDs

This component has a specific orientation. This component is also very heat sensitive. *I recommend a soldering iron temp of 260°C.*

* Line the largest pad of the LED up with the pad that is outlined with a white box on the PCB.

* Apply flux to the pads where the LED will sit on the PCB.
* Tin one of the pads with a small amount of solder.
* Pick up the LED with tweezers. While reflowing the solder, set the led down in the correct orientation on the solder. Do not leave the iron near on the pad or the solder for more than ~ 2 seconds, as you risk burning the LED.
* Leave the LED you just placed on the PCB (don't solder the other pads yet) and move onto the next LED with the same process we just did.
* There are six LEDs on the bottom of the board and one on the top, between the two headers 
* After completing all 7 LED's, go back solder the second pad of each LED. Repeat this process for each LED until they are all soldered. The main goal is to let them cool down before moving onto the next pad.
* If you can't get the LED's working, don't get discouraged as they are very tricky and hard for most people :)

4. Reset switch

This is very similar to the LEDs but the reset switch has no specific orientation. The reset switch goes on top of the board in the upper right - look for the pad.

5. Layout

Before you install the stabilizers and switch sockets, you'll want to decide on your layout. The TG4X supports a variety of layouts for the top and bottom row. I highly recommend putting keycaps onto some switches and putting them in place to make sure it's _exactly_ what you want and you have the right size caps for what you want to do. 

5. sockets 

This step only applies if you're using hot swap sockets (which will be true for most Boardsource sourced versions of this kit.)

You'll be placing one socket for each switch. Sockets go on the back side of the board.

Note that nearly all the sockets are oriented the same way but two will be flipped the other way. This is fine; two switches will just be "upside down" relative to the others.

1. Place the sockets in the designated positions based on your switches.
2. Apply solder to the small metal pads on each side. Make sure it flows between the two metal contacts. 

6. stabs

Lube and 

7. switches into plate
8. rest of switches
9. mcu
19. standoffs and bottom!
11. qmk

