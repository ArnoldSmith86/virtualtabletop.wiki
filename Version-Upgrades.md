# Version Upgrades
Some changes to VTT require all added games to be upgraded/migrated to a newer version. The difference to a regular server update is that a Version Upgrade affects the JSON in your uploaded VTT files, so it's no longer compatible with earlier versions of VTT*. We will announce these changes a couple of days before making the changes, so you have time to ask questions or prepare your games for the change (if needed).

We will try our best to make the migration process painless for you, so existing games don't break. With each version upgrade, we will explain the change and explicitly tell you what actions (if any) you may want to take. If you do notice any unexpected problems after an upgrade, let us know in Discord. 

(*) If all you do is make and play games on the virtualtabletop.io website, you don't have to worry about version compatibility. You may only experience issues if you try to play a v2 game in an environment that still runs v1.


## v2 (implemented 16/04/2021)
Breaking Changes / Required Actions: **none***<br>
Pull Request: [#83](https://github.com/ArnoldSmith86/virtualtabletop/pull/83)

The default `mode` for `SELECT` button operations is changed to `"set"` (it used to be `"add"`). If your v1 based JSON isn't already configured to use a specific mode, it will be changed to specifically use the `"add"` `mode` in order to ensure the game logic does not break.

_*Please note: if you change the `SELECT` `mode` through `applyVariables` or even edit `clickRoutines` using buttons, you will have to update them manually._

Example change when _no_ mode had been specified:
```JS
v1
{
  "func": "SELECT",
  "source": "all",
  "property": "width",
  "relation": ">=",
  "value": 50,
  "collection": "myCollectionName"
}

v2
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

# Planned Version Upgrades

These upgrades have not happened yet and their contents and order might still change.

This is just a rough roadmap of what we have in mind

## v3
Breaking Changes / Required Actions: **none**

The LABEL button operation works on labels as well as buttons and basicWidgets, so the `label` parameter is renamed to `widget`.

```JS
v1-v2
{
  "func": "LABEL",
  "label": "myid",
  "value": "my text"
}

v3
{
  "func": "LABEL",
  "widget": "myid",
  "value": "my text"
}
```

## v4
Breaking Changes / Required Actions: set operands in COMPUTE operations to 1 instead of relying on the default value of 1

The COMPUTE operation is no longer using a default value of 1 for each operand. If your v1-v3 based JSON isn't already configured to use a specific value for operands 1-3, the COMPUTE operation may generate no valid (or an unexpected) result.

## v5
Breaking Changes / Required Actions: none (unless you're using applyVariables for a `count` parameter)

The default value of the `count` (or `max`) parameter in nearly all button operations is set to 999999 (i.e. "unlimited") instead of sometimes 0 or 1. Also, a value of 0 is interpreted as "none" instead of "all (unlimited)". If your v1-v4 based JSON isn't already configured to use a specific value for `count`, it will be changed to _null_ (i.e. removed) or 1 (depending on the operation's former default value) in order to ensure the game logic does not break. The `max` parameter in SELECT is renamed to `count` for sake of consistency. The only button operation that continues to use 1 as a default value for `count` if CLICK.

## v6
Breaking Changes / Required Actions: none

The collection `thisButton` is renamed to `thisWidget` as clickRoutines are no longer limited to buttons.