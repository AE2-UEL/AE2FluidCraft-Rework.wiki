You will need **ME Fluid Pattern Terminal** to code a pattern with fluid.

<img src="https://user-images.githubusercontent.com/60341015/178489265-6471c6ed-c8ee-4aaf-9d47-d34ab6cab162.png" width="400">

You only need to click the slot with the fluid container, and the terminal will automatically convert it to the fluid in it.

<img src="https://user-images.githubusercontent.com/60341015/178490548-28ca8089-1ce8-4e65-a63c-96563ab1663d.png" width="400">

You also can click mouse middle button to open amount change GUI:

<img src="https://user-images.githubusercontent.com/60341015/193410419-e3bd2b27-204f-44fd-9276-c9f2ceedd0f5.gif" width="600">

If you installed Not Enough Items/Just Enough Items, you can click the '?'/'+' button to transfer the recipe to pattern directly.
<img src="https://user-images.githubusercontent.com/60341015/178493201-52d6f8d2-d805-41d9-a022-d54a5bf44cfe.png" width="400">

Notice: You also can encode fluid as output product. It doesn't have any limitation on the types of input/output ingredient.

The encoded pattern with fluid:
<img src="https://user-images.githubusercontent.com/60341015/178494162-4581b17a-1c28-4abf-9d66-48204f6b7888.png" width="40"><br>
Now you can put it in ME Interface or [ME Dual Interface](https://github.com/GlodBlock/AE2FluidCraft-Rework/wiki/ME-Dual-Interface) like normal patterns.

[1.7.10]
When you put the fluid pattern in **[ME Dual Interface](https://github.com/GlodBlock/AE2FluidCraft-Rework/wiki/ME-Dual-Interface)**, it will output the fluid in pattern direcly.

<img src="https://user-images.githubusercontent.com/60341015/178498401-5e9e7e1b-121e-446f-bfdc-cb449964179e.gif" width="600">

If you put the fluid pattern in **ME Interface**, it will output the fluid packet instead of the real fluid.

<img src="https://user-images.githubusercontent.com/60341015/178501231-ac1eea36-b497-4312-b815-7efee077a0f0.png" width="400">

The fluid packet can be turn back to real fluid with **[ME Fluid Packet Decoder](https://github.com/GlodBlock/AE2FluidCraft-Rework/wiki/ME-Fluid-Packet-Decoder)**

It is an intended feature, you can turn this off in config file:
```
# Enable this to make normal ME Interface can emit fluid with fluid pattern, like the Fluid Interface. [default: false]
    B:"No Fluid Packet"=false
```
Set it true and ME Interface will output real fluid like [ME Dual Interface](https://github.com/GlodBlock/AE2FluidCraft-Rework/wiki/ME-Dual-Interface)

[1.12.2]

You can put the pattern in **[ME Dual Interface](https://github.com/GlodBlock/AE2FluidCraft-Rework/wiki/ME-Dual-Interface)** and **ME Interface**.

Click the button to enable/disable the fluid packet mode:

<img src="https://user-images.githubusercontent.com/60341015/193410079-c7a5903d-8348-4f30-a3e9-6fb26831e548.png" width="400">

In fluid packet mode, the interface will send fluid packet item. In real fluid mode, it will send to real fluid.
