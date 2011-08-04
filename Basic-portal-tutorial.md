Multiverse-Portals is a complement to Multiverse that is relatively easy to use (like Multiverse-Core). Here is a short outline of how to use Multiverse-Portals to create gateways to your worlds!

##Introduction

**PICTURE OF PORTAL GOES HERE LOLZ**

**Multiverse-Portals** provides portals between worlds, similar to vanilla portals, except the destination can go ANYWHERE, as opposed to just the nether. Note that the Nether portal blocks (the purple things that make the portals make the weird sound) does not happen with these portals, but the portals can have water or lava placed into them for a more authentic experience. Multiverse-NetherPortals can be used to make portals that use the purple portal blocks and make the crazy sound (with the warp effect).

##Making your selection
To create your first portal, you must select the region to make the portal. It must be a rectangular region, and can be three-dimensional. First, give yourself the portal tool (/mvp wand). Second, start by selecting the first corner.

**PICTURE OF MAKING FIRST SELECTION GOES HERE**

Third, you select the second corner, on the opposite portion.

**PICTURE OF MAKING SECOND SELECTION GOES HERE**

After this you now have your portal selection.

##Making your portal
Ok, you now have your portal selection. Now create it! Do:

`/mvp create newportal`

**PICTURE OF PORTAL CREATION GOES HERE**

And **tada**! You have made your first portal!

##Make it go somewhere
Now, to build your second portal! Make your selection on the second portal, just as above, then do:

`/mvp create newportal2 p:newportal`

Alternatively, you can use `w:worldname` to make it go to another world's spawn, or `here` to make the portal go to the position you were at when you ran the command, or other advanced things (refer to the documentation).

##Modify the original portal
Now, you want your original portal to go to the second portal! Easy enough:

`/mvp select newportal`

To select your original portal (since it's made), and then do:

`/mvp modify dest p:newportal2`

To make it go to the new portal.

##Removing the portal
So you're sick of your portal and want it gone? Well, destroying the edge blocks won't work (this is intentional), but you can do this:

`/mvp remove newportal`

And your original portal is destroyed. Note all portals linking to it will now be **broken**!