_Here are some examples of how to use the properties, actions and events the plugin
adds to SimHub._

### Fade dashboard in and out, based on engine status

Apply the following Javascript to the opacity element of a black rectangle that
covers all of the dashboard. Lock it’s position and hide it in the editor so you
can continue working on your dashboard.

```js
if (root.opacity == null) {
    root.opacity = 100;
    root.targetOpacity = 100;
}

root.targetOpacity = $prop('DataCorePlugin.GameRawData.Drivetrain.EngineEnabled')
    ? 0 : $prop('TruckSimulatorPlugin.Engine.Starting') ? 50 : 100;

if (root.opacity != root.targetOpacity) {
    if (root.opacity > root.targetOpacity) {
        root.opacity = root.opacity - 5;
    }
    else
    {
        root.opacity = root.opacity + 5;
    }
}

return root.opacity;
```

### Switching the dashboard between metric and imperial measurements

Depending on where you’re driving you may want to switch the dashboard between
metric and imperial measurements, so that it will match the road signage for the
area in which you are driving.

In the NCALC binding of a text field "Text" value, enter the following:

```js
if([TruckSimulatorPlugin.Dash.DisplayUnitMetric],
    [DataCorePlugin.GameData.NewData.SpeedKmh],
    [DataCorePlugin.GameData.NewData.SpeedMph]
)
```

Then in SimHub’s "Controls and events" section, bind a key under "Controls" to the
target `TruckSimulatorPlugin.SwitchDisplayUnit`. Then, whenever you hit that key,
your dashboard speedometer will flip between metric and imperial units.

This can also be used for other attributes of that can be switched between the two
units.
