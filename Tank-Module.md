Imho an odd feature. A tank inside a frame. It looks quite nice tho since the liquid is rendered inside 👍 

[IMAGE]
***
### Details
**Standard Interaction**
   * [RC] With a full bucket (or other item that can output liquids on right click) in hand the frame will be filled.
   * [RC] With an empty bucket (or other item that can input liquids on right click) in hand the frame will be drained.

**Screwdriver interaction**
   * cycle through 3 modes (even more odd!)
      * None: does nothing extra
      * Input: drains attached tanks periodically
      * Output: fills attached tanks periodically

**Attached Interaction**
   * allows drain/fill mechanics

**Config**
   * TankFrameCapacity = The Capacity of the tank module in buckets [default=4b]
   * TankTransferRate = how many drops/s the tank transfers in input/output mode [default=162drops] (1620drops=1Bucket)
      * setting this to 0 will also disable fluid transfer
   * DropFluidOnTankRemove = Fluid will be spilled into the world flooding everything [dafault=false]

**Recipe**

![](https://i.imgur.com/jrP12h5.png)