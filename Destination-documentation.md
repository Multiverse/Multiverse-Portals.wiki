TODO: Write this page better:

Here are a bunch of examples of destinations explained:
## Portal Destinations
`/mvpm dest p:portal`   
`/mvpm dest p:portal:n`   
`/mvpm dest p:portal:sw`

These are examples of the `PORTAL` destination type. Portal destination types are ONLY available if you have Multiverse-Portals installed. If you want players to face a different direction when being placed at the destination, you can add any of the following with a colon (as shown twice above) `n,e,s,w,ne,nw,se,sw`

## World Destinations
`/mvpm dest world`   
`/mvpm dest world:n`   
`/mvpm dest w:world`   
`/mvpm dest w:world:se`   

World destinations can be prefixed with a `w:` but it is not required. If no prefix is found for a destination, it is assumed to be a world. You can also add a direction to spawn a player in a world just like with portals.

## Exact Destinations
`/mvpm dest e:world:0,0,0`   
`/mvpm dest e:world:0,0,0:0:0`

Exact destinations are useful if you know exactly where someone should spawn, but they're difficult to set, as that's a lot to type! Luckily, an easy way of setting an exact destination is by using: `/mvpm dest here` this will set the destination to an exact dest of your current location, __including where you are looking__. This is great if you want people to spawn looking at your awesome creations!