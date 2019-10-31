## Immediate


### AES

* implement CCM encryption (requires test case)
* implement CCM extra shit (MAC size, MAC from register or from FIFO, extra-len shit) (requires test cases)
* check if zero-len produces an IRQ
* measure and implement delays for the various operations


### SD/MMC

* throw it out and rewrite it up to melonDS standards (check hardware, measure delays, etc)
* test case: Flipnote Studio saving


### Camera

* implement basic camera stub that gets shit booting


### General

* make it more user-friendly
* merge regular melonDS into it (upgrade to 0.8.3-DSi, if you will)