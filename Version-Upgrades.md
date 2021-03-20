# Version Upgrades
We will soon begin to make changes to VTT that require all added games to be upgraded/migrated to a newer version. The difference to the regular server update is that a Version Upgrade affects the JSON in your uploaded VTT files, so it's no longer compatible with earlier versions of VTT*. We will announce these changes a couple of days before making the changes, so you have time to ask questions or prepare your games for the change (if needed).

We will try our best to make the migration process painless for you, so existing games don't break. With each version upgrade, we will explain the change and explicitly tell you what actions (if any) you may want to take. If you do notice any unexpected problems after an upgrade, let us know in Discord. 

(*) If all you do is make and play games on the virtualtabletop.io website, you don't have to worry about version compatibility. You may only experience issues if you try to play a v1.01 game in an environment that still runs v1.0 (and vice versa).


## v1.01
Breaking Changes / Required Actions: none

The default mode for SELECT button operations is changed to "set" (used to be "add"). If your v1.0 based JSON isn't already configured to use a specific mode, it will be changed to specifically use the "add" mode in order to ensure the game logic does not break.

Example change when _no_ mode had been specified:
```
v1.0
{
  "func": "SELECT",
  "source": "all",
  "property": "width",
  "relation": ">=",
  "value": 50,
  "collection": "myCollectionName"
}

v1.01
{
  "func": "SELECT",
  "source": "all",
  "property": "width",
  "relation": ">=",
  "value": 50,
  "collection": "myCollectionName",
  "mode": "add"
}
```
```