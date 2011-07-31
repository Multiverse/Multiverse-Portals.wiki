# MV-Portals Command Reference

# Multiverse Command Reference

If you're looking for the [Multiverse-core](https://github.com/Herocraft/Multiverse-Core/wiki/Command-Reference) or [Multiverse-NetherPortals](https://github.com/Herocraft/Multiverse-NetherPortals/wiki/Command-Reference) Command References, click the links!

## <a name="list"></a>List Command
#### Description:
Displays a listing of all portals.
#### Usage:
`/mvp list [WORLD]`
#### Example:
`/mvp list`

`/mvp list space`
#### Aliases:
`mvp list, mvpl, mvplist`
#### Permission:
`multiverse.portal.list`

## <a name="select"></a>Select command
#### Description:
Selects a portal so you can perform multiple modifications on it.
#### Usage:
`/mvp select {PORTAL}`
#### Example:
`/mvp select spaceportal`
#### Aliases:
`mvp wand, mvpw, mvpwand`
#### Permission:
`multiverse.portal.select`

## <a name="wand"></a>Wand
#### Description:
Gives a Portal Creation Wand (wooden axe by default), used to select areas for portal creation. This will only work if you are NOT using WorldEdit, unless the WorldEdit or MultiVerse wands are changed to a different item.
#### Usage:
`/mvp wand`
#### Example:
`/mvp wand`
#### Aliases:
`mvp wand, mvpw, mvpwand`
#### Permission:
`multiverse.portal.givewand`

# <a name="info"></a>Portal information
#### Description:
Displays information about a portal.
#### Usage:
`/mvp info {PORTAL}`
#### Example:
`/mvp info spaceportal`
#### Aliases:
`mvp info, mvpi, mvpinfo`
#### Permission:
multiverse.portal.info

# <a name="create"></a>Create portal
#### Description:
Creates a new portal, assuming you have a region selected (use the [wand](#wand) to select a region). Destination can be set to where you want the portal to go, otherwise it will be set to teleport all players to the position you were at when you created it (`here` can also be used as the destination for the same purpose).

Destination can either another portal (`p:portalname`), world (`w:worldname`), position (e:WORLD:X,Y,Z[:PITCH:YAW]), or current position (`here`).
#### Usage:
`/mvp create {NAME} [DESTINATION]`
#### Example:
`/mvp create spaceportal space`
#### Aliases:
`mvp create, mvpc, mvpcreate`
#### Permission:
`multiverse.portal.create`

# <a name="debug"></a>Debug mode
#### Description:
Instead of teleporting you to a place when you walk into a portal you will see the details about it. With no params, the command toggles the current on/off state.
#### Usage:
`/mvp debug [on|off]`
#### Example:
`/mvp debug`
#### Aliases:
`mvp debug, mvpd, mvpdebug`
#### Permission:
`multiverse.portal.debug`