# Frequently Asked Questions

Here no open questions should be!

---

### How long does it take for a full update of the Matrix?

Given is:
- two MY9221 chips
- 208 bit per chip (16 bit command and 12x16 bit data) = 4 RGB LEDs
- the latch needs 221.19 (220us + 4x0.07us + 3x0.23us + 0.2us+2x0.01us)
- ???

### How works the latch functionality on the MY9221 chip?

You must send the right data to the MY9221 chip and latch this. It means you will transmit the data from the shift register to the PWM generator. With this function you activate the data and the LEDs switching on or something like this.

### How works the daisy chain mechanism?

For the moment I'm thinking this is the right sequence:
 - sending the first 208 bit (16 bit command and 12x16 bit data) 
   - 1st chip has the data
   - 2nd chip dont care
 - sending the second 208 bit (FIFO behavior)
   - 1st chip has the 2nd data
   - 2nd chip has the 1st data
 
 > I'll check this with an experiment :smile:

### Is it possible to set only one pixel in the matrix?

No, this is not possible. Because the MY9221 need everytime a full data transmission. You have to send the 16 bit command and twelve times the 16 bit data. So you have to update every time the whole chip.

---

> Thank you for your help.