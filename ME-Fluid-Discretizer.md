The **ME Fluid Discretizer** is a device that, when attached to ME network, exposes the contents of its fluid storage grid as items, which take the form of "fluid drops".

It does this by functioning as a sort of storage bus: when fluid drops are removed from its storage via the item grid, it extracts the corresponding fluid from the fluid grid.

Conversely, when fluid drops inserted into its storage via the item grid, it injects the corresponding fluid into the fluid grid.
Each fluid drop is equivalent to one mB of its respective fluid, which means a full stack of them is equivalent to 64 mB.
But these drops are only worked as helper items, **they don't have an actual usage**.
So you would better not mess with these drops to avoid possible bugs.

This is the central mechanic that makes fluid autocrafting possible.<br>
Every AE network only need one ME Fluid Discretizer. If you put multiple ME Fluid Discretizer in the network, it will cause some visual bugs.<br>
Note that the only way to convert between fluids and fluid drops is a discretizer attached to an ME network.<br>
While you could theoretically use this as a very convoluted method of transporting fluids, it is not recomomended to do so.<br>

A simple setup to begin fluid crafting. (The leftmost block is ME Fluid Discretizer)<br>
![2022-06-07_18 04 06](https://user-images.githubusercontent.com/60341015/172354199-ae62c0e2-909c-42d4-80a7-5a4be662981a.png)<br>

|ME Fluid Terminal|ME Terminal|
|----|----|
|<center><img src="https://user-images.githubusercontent.com/60341015/172354320-0f043a3c-90e1-4d4e-809c-8a157ed09324.png"></center>|<center><img src="https://user-images.githubusercontent.com/60341015/172355114-614f1639-393c-42ff-9f75-055111148bd2.png"></center>|

These drops won't occupy the item storage space, so don't worry about they will take up all your 64k storage cells.


