_These are the additional properties added by the TruckSimulatorPlugin, and a
brief description of the functionality they add._

## Damage

### `[TruckSimulatorPlugin.Damage.WearAverage]`

The calculated average of all damage (Cabin, Chassis, Engine, Trailer,
Transmission and Wheels) as a percentage. Useful to see an overall state of
current damage.

### `[TruckSimulatorPlugin.Damage.WearWarning]`

Flips from false to true when `WearAverage` reaches a specified value (default
5%, configurable in settings). Can be used to turn a dashboard light on to
indicate that you need to visit a service station. Handy for keeping the costs
of damage repair at a maintainable level.

## Dashboard

### `[TruckSimulatorPlugin.Dash.DisplayUnitMetric]`

Bind a key to the related action `TruckSimulatorPlugin.SwitchDisplayUnit`, and
this becomes a condition that allows you to flip between metric and imperial
units on the fly. Great for when you’re switching from the UK into mainland
Europe, and want to have your dashboard showing the local units.

## Drivetrain

### `[TruckSimulatorPlugin.Drivetrain.EcoRange]`

Each of the trucks has a range indicated on the RPM gauge, that lets you know if
you’re in the economical range. This flips to true when that is the case.

> This property is currently considered Work in Progress, and may not reflect
the RPM range of all trucks.

### `[TruckSimulatorPlugin.Drivetrain.FuelRangeStable]`

Reports the same as the `Drivetrain.FuelRange` property, but where it has a
problem that means it drops down to 0 irregularly, this property will report the
last known good value instead.

### `[TruckSimulatorPlugin.Drivetrain.GearDashboard]`

Reports largely the same as the `Drivetrain.GearDashboard` property, but takes
into account crawler gears, and shows them as `C1` and `C2`. Reverse gears are
shown as `R1`, `R2` etc instead of `-1`, `-2` and so on.

## Engine

### `[TruckSimulatorPlugin.Engine.Starting]`

This will be true whilst the engine is starting up, but false otherwise.

## Job

### `[TruckSimulatorPlugin.Job.InProgress]`

Switches to true whenever you’re actively working on a job.

### `[TruckSimulatorPlugin.Job.Status]`

Is one of `none`, `taken`, `loading`, `ongoing`, `completed` or `abandoned`
depending upon the status of the current job you're working on

### `[TruckSimulatorPlugin.Job.NextRestWarning]`

Switches to true whenever you have less than one in-game hour remaining till
your next required rest stop.

### `[TruckSimulatorPlugin.Job.OverSpeedLimit]`

A simple flag that is `true` when you’re over the speed limit. The speed limit
in this case is considered to be the current speed limit of the road, plus three
(configurable in settings). This ensures that there is a small margin available,
so that speeds that match exactly aren’t considered over the limit.

### `[TruckSimulatorPlugin.Job.OverSpeedLimitPercentage]`

As you rise above the speed limit, this moves from 0-1 representing a percentage
of how far over the limit you are. By default, this considers current speed
limit of the road plus three (configurable in settings), to be 100% over the
speed limit. This can be used to make smooth transitions of elements to
represent a warning of being above the speed limit, and into the area that a
fine is likely.

### `[TruckSimulatorPlugin.Job.Minutes]`

Intended to be used with the following properties;

### `[TruckSimulatorPlugin.Job.TotalHoursLeft]`

To show the minutes that go alongside the current days or hours remaining.

### `[TruckSimulatorPlugin.Job.TotalDaysLeft]`

Returns the total number of days remaining as set by the current job.

## Lights

### `[TruckSimulatorPlugin.Lights.HazardWarningOn]`

A shortcut method that checks to see if both left and right turn signals are on.
This is only ever the case when the hazard warning lights are showing.

## Localisation and ASCII safe variants

### `[Job.ASCII.CitySource]`
### `[Job.ASCII.CityDestination]`

These two properties return ASCII safe variants of the city source and
destination, allowing them to be safely used on displays which don't support
extended character sets, such as the 16x2 and 20x4 LCD screens.

### `[Job.L10N.CitySource]`
### `[Job.L10N.CityDestination]`
### `[Job.L10N.CountrySource]`
### `[Job.L10N.CountryDestination]`

These four properties display the city source and destination in a localised
variant. For example, with the langague set to "English (United Kingdom)", this
property will report "Copenhagen" instead of "København" which you get from the
game's default SDK data.

### `[Job.ASCII.L10N.CitySource]`
### `[Job.ASCII.L10N.CityDestination]`
### `[Job.ASCII.L10N.CountrySource]`
### `[Job.ASCII.L10N.CountryDestination]`

These four properties do the same as above, but in ASCII safe variants. For
example, the French localisation "Saint-Alban-du-Rhône" is exactly the same, as
it's a city in France, for display on LCD screens, these properties would
convert to "Saint-Alban-du-Rhone" instead.

## Navigation

### `[TruckSimulatorPlugin.Navigation.Minutes]`

Intended to be used with the following properties;

### `[TruckSimulatorPlugin.Navigation.TotalHoursLeft]`

To show the minutes that go alongside the current days or hours remaining.

### `[TruckSimulatorPlugin.Navigation.TotalDaysLeft]`

Returns the total number of days remaining as set by navigation.
