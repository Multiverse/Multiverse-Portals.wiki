## <a name="perm"></a>Multiverse Portals Permissions
Multiverse-Portals allows you to control who can use portals via permissions! When you create a portal, it automatically creates a permission: `multiverse.portal.access.PORTALNAME`. If a player _has_ `multiverse.portal.access.PORTALNAME`, then they can enter that world.

For this reason, Portals are CaSe__InSeNsIiTiVe__, meaning `MyPortal` is the __same__ as `myportal`.

**NOTE:** Ensure you have opfallback **disabled** in your Multiverse-Core `config.yml`. If `opfallback` is set to `true` (and it is by default currently) _anyone_ can use _any_ portal.

If you give a user `multiverse.portal.access.*` they can go use all portals.