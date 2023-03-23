

# FTC Power Monitoring

<i>2-7-2023 preliminary draft</i>

<i>3-7-2023 appended sections on Total Current and Servo Bus Current</i>

<i>3-9-2023 added Servo Current Datalog Example</i>

## Introduction
This article describes FTC programming features for monitoring a robot's electrical load.

**Robot power consumption** deserves more attention, with the growing popularity of low-geared drive motors, holonomic wheels, high-torque servos, and generally reaching for peak hardware performance.

Drawing high power can cause temporary circuit overload, with symptoms that **may appear** as code interruption, loss of Wi-Fi communication, electrostatic discharge (ESD), device malfunction, etc.

These symptoms can lead to fruitless troubleshooting, when the **root problem** may be electrical load (power consumption).

Electrical Power is the product of Voltage and Current:

<p align="center"><i><b>P (Watts) = Voltage (Volts) x Current (Amps)</b></i></p>

To monitor power, you can separately monitor or estimate the **voltage** and **current** levels.

Many thanks to [**@gearsincorg**](https://github.com/gearsincorg) and [**@Windwoes**](https://github.com/Windwoes) for their technical input.

<i>After this article's Summary are sections on optional SDK features: Total Current, Servo Bus Current, and Alternate Interfaces.</i>

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki#FTC-Power-Monitoring]]</i><p>

## Monitoring Voltage 

Voltage is provided by the robot's 12V battery and is generally uniform throughout the DC motor controllers.  Voltage tends to decrease with higher or longer load on the battery.

The FTC [**SDK**](https://javadoc.io/static/org.firstinspires.ftc/RobotCore/8.1.1/index.html?overview-summary.html) provides an interface (like a class) and method for reading the robot voltage level.  

In FTC Blocks, open the menu for Sensors, then VoltageSensor.  You will see only the following Block:

<p align="center">[[https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki/images/030-Blocks-menu-CH.png]]</p>

If your robot has a configured REV Expansion Hub, this option will appear:

<p align="center">[[https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki/images/035-Blocks-menu-EH.png]]</p>

<i>"Expansion Hub 2" indicates this Hub's **address** is 2.  The address can be changed in the FTC apps.</i>

There are no device-specific voltage Blocks, since the DC motor controllers' voltage level is generally uniform.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki#FTC-Power-Monitoring]]</i><p>

In Java, add this line to your class/interface import statements:

```java
import com.qualcomm.robotcore.hardware.VoltageSensor;
```

Then declare a sensor object, inside the OpMode class, with any name you prefer:

```java
private VoltageSensor myControlHubVoltageSensor;
```

or, for example,

```java
private VoltageSensor myExpansionHub2VoltageSensor;
```

With your other hardware assignments, assign the voltage sensor to your object name:

```java
myControlHubVoltageSensor = hardwareMap.get(VoltageSensor.class, "Control Hub");
```

or, for example, 

```java
myExpansionHub2VoltageSensor = hardwareMap.get(VoltageSensor.class, "Expansion Hub 2");
```

Now you can create a variable to store the voltage level:

```java
double robotVoltage;
```

Store (or just read) the voltage as follows:

```java
robotVoltage = myControlHubVoltageSensor.getVoltage();
```

or, for example,

```java
robotVoltage = myExpansionHub2VoltageSensor.getVoltage();
```

If you display this value as Telemetry, it should stay close to the reported battery level in the large green rectangle.  Slight variations may be due to rounding or timing differences.

<p align="center">[[https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki/images/040-DS-telemetry.png]]</p>

Some FTC teams want only the robot's voltage level, to adjust other parameters for driving or mechanisms.  They hope to achieve more predictable performance, as the robot battery charge decreases during a match or changes from match to match.

Other teams may be interested in the **power consumption** of one or more devices, thus monitoring or estimating both voltage and current values.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki#FTC-Power-Monitoring]]</i><p>

## Motor Current (FTC Blocks)

With a relatively constant voltage applied, a motor or servo that works harder will consume more electrical current.  This consumption, or **draw**, can change quickly as the device load changes.  Common examples are a drive wheel hitting an obstacle, or a servo reaching a hard limit.

Current draw can vary within the overall control system, down to a single device.  The FTC SDK provides classes and methods for reading the current draw of an **individual DC motor**.

In FTC Blocks, look under Actuators, DcMotor, Extended.

<p align="center">[[https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki/images/100-Blocks-current.png]]</p>

The `getCurrent()` Block reads the current draw of the specified DC motor.

The three other related Blocks allow you to set (and read) a **Current Alert** or limit, above which the Boolean `isOverCurrent` changes from False to True.  This is a convenient way to identify when a motor is working "too hard".

You are welcome to create your own custom thresholds using Variables.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki#FTC-Power-Monitoring]]</i><p>

## Motor Current (Java)

In Java, add this interface (like a class):

```java
import com.qualcomm.robotcore.hardware.DcMotorEx;
```

"Ex" means **extended**; this interface adds almost 20 methods not included in the basic interface `DcMotor`.  These include the 4 motor-current methods shown in Blocks above.

Your old/existing code probably had standard assignments like this:

```java
private DcMotor myTestMotor;
myTestMotor = hardwareMap.get(DcMotor.class, "test_motor");
```

Change this to use the **extended** interface:

```java
private DcMotorEx myTestMotor;
myTestMotor = hardwareMap.get(DcMotorEx.class, "test_motor");
```

Now you can create and use a variable to store that motor's current draw:

```java
double testMotorCurrent;
testMotorCurrent = myTestMotor.getCurrent(CurrentUnit.AMPS);
```

The other 3 related methods are:

- `setCurrentAlert​(double current, CurrentUnit unit)`
- `getCurrentAlert​(CurrentUnit unit)` which returns type `double`
- `isOverCurrent()` which returns type `boolean`


Actual usage in an OpMode might look like this:

```java
myTestMotor.setCurrentAlert​(0.200, CurrentUnit.AMPS);

telemetry.addData("myTestMotor current alert (Amps)", myTestMotor.getCurrentAlert(CurrentUnit.AMPS));
telemetry.addData("Is test motor current over the alert limit?", myTestMotor.isOverCurrent());
telemetry.update();
```

Besides robot protection, this feature could also be **used as a sensor** to detect resistance against a motor.  For example, the robot might purposely "square up" against a perimeter wall or game fixture.  Or a mechanism might reach a hard stop, indicated by a sharp increase in motor current.

If you need more than one alert level for a particular motor, use your own variables and Boolean tests.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki#FTC-Power-Monitoring]]</i><p>

## Datalogging Motor Power

Motor loads change quickly, often faster than the human eye can observe its causes and electrical effects.  **Datalogging** is a powerful tool for evaluation, and easy to implement in FTC.  More information is available at [**this tutorial**](https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Datalogging).

<p align="center">[[https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki/images/120-datalogging.png]]</p>

Imagine a chart of motor power consumption, with **time-stamps**, compared to a video of a robot testbed action or sequence (or a  test match).  You can follow along with the action, observing the charted **actual** voltage and motor current, as it happens.

Or, the datalog chart can include time-stamped events or **milestones** posted by your own code (e.g. activating a mechanism).

<i>Also see the optional section **after** this article's Summary, called [**Servo Current Datalog Example**](https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki#servo-current-datalog-example).</i>

With datalogging, there's much less guesswork.  **Now that's power!**

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki#FTC-Power-Monitoring]]</i><p>

## Servo Stall Current

The FTC [**SDK**](https://javadoc.io/static/org.firstinspires.ftc/RobotCore/8.1.1/index.html?overview-summary.html) does **not** provide the current draw of a individual servo.  Instead, you can estimate the servo's **maximum draw**, as described here.

<i>Other options include [Disabling Servos](https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki#disabling-servos---introduction) and monitoring 
[Servo Bus Current](https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki#servo-bus-current), covered farther below.

<p align="center">[[https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki/images/150-servo-specs.png]]</p>

Find your servo's specifications, from the manufacturer or reseller; three examples are shown above.

The [goBILDA servo](https://www.gobilda.com/2000-series-dual-mode-servo-25-3-speed/) shown at left, draws 2000 mA (2.0 Amps) **at stall**, when powered by 4.8V.  Stall, or peak current, happens when the servo tries but cannot physically reach a commanded position.

That servo draws 2500 mA at 6.0V.  The REV Control and Expansion Hubs provide 5.0V at the [**servo ports**](https://docs.revrobotics.com/duo-control/control-system-overview/control-hub-basics#servo-port-specifications).  So you can estimate this servo's **peak current draw as 2100-2200 mA**.

<i>The REV [Servo Power Module](https://www.revrobotics.com/rev-11-1144/) provides <b>6.0V</b> to each servo port.</i>

Note that **each pair** of REV Hub servo ports provides 2.0 Amps.  So, even one goBILDA servo can overload a port pair (i.e. ports 0-1, 2-3 and 4-5).  Two such servos at stall, on the same port pair, is a danger to be avoided.

Again: place each heavily loaded servo on its own REV Hub port pair, when possible.

<i>The 5V supply for servos on the REV Control Hub and Expansion Hub is thought to be relatively constant under load.  5V is far below the source voltage provided by the 12V (nominal) robot battery.  For this reason, attention focuses on the **current draw** of servos.</i>

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki#FTC-Power-Monitoring]]</i><p>

## Servo Stall Discussion

As shown in the marketing images above, some servos can draw even higher than 2.2 Amps.  The higher-capacity REV [Servo Power Module](https://www.revrobotics.com/rev-11-1144/) can provide port-limit relief, but does not address total robot power consumption.

It's possible to set up a [testbed](https://www.adafruit.com/product/574) in your robotics workshop, to directly measure the stall current of your servos at 5.0V or 6.0V.  The actual performance of each servo may vary from the manufacturer's generic specifications.

Have you been operating at stall?  The short answer is: probably YES.  If the servo gets too hot to touch, that's a clue!

<p align="center">[[https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki/images/155-burned-servos.png]]</p>

<i>Many teams find out too late -- from "the magic smoke" or "that funny smell".</i>

Do you **need** to operate at stall?  You may think so, for example, when grabbing a hard object with a hard grabber.  Try instead to use grippy, cushioning material such that the servo is **compressing only the cushion**, just enough for a secure grip.  Avoid commanding the servo to a **physically impossible position**, i.e. beyond the hard limits of object and grabber.

<i>Tip: consider a thick under-layer of cushion, and a top layer with excellent grip.</i>

<p align="center">[[https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki/images/160-gripper.png]]</p>
<p align="center"><i>image credit: [[FTC team 14295|https://ftcscout.org/teams/14295]] <b>Operation T.A.C.</b></i></p>

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki#FTC-Power-Monitoring]]</i><p>

## Disabling Servos - Introduction

The FTC [**SDK**](https://javadoc.io/static/org.firstinspires.ftc/RobotCore/8.1.1/index.html?overview-summary.html) does provide **some power management** relating to servos.  Namely, you can **disable** and **re-enable** all servos on a **servo controller**, or an **individual servo**.   A "servo controller" covers the entire set of 6 ports on a REV Control Hub or a single REV Expansion Hub.

This article describes behavior for **conventional analog servos** plugged directly into a Control Hub or Expansion Hub.  Behavior will be different, of course, for Continuous Rotation (CR) servos controlled by Power (or speed), not by Position.  And some **digital servos** have a "fail-safe" or similar feature, where the servo tries to move to its **last commanded position** if the PWM signal is lost.  This feature may be permanent or can be toggled on/off with a programming device -- teams should learn and manage this behavior, to avoid serious problems.

**Note that "Disabled" here does not necessarily mean "de-energized".**

"Energized" means **+5V is supplied** to the pair of red-coded and black-coded pins.  "De-energized" means **zero voltage** is measured across those pins.

"Disabled" here means that the third, white-coded pin supplies **no PWM signal**.  Without that signal, an analog servo cannot move to or hold a position.  The servo spline or horn can be rotated by hand, without powered resistance.  This "limp" state is possible even when the servo port is energized.

If your interest is to eliminate any possible residual, unnecessary or rogue current draw by a servo port, you might prefer the **de-energized** state.  However the FTC SDK offers more direct control over the **Disabled** state.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki#FTC-Power-Monitoring]]</i><p>

## Disabling Servos (FTC Blocks)

In FTC Blocks, look under Actuators, ServoController.

<p align="center">[[https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki/images/200-Blocks-servo-disable.png]]</p>

The `pwmDisable` Block disables all servos on the servo controller (Control Hub in this example).  Any configured Expansion Hub would appear in the drop-down menu, to disable the servos on that Hub.

The other related Blocks work as follows:

- `pwmEnable` enables all servos on the servo controller

- `PwmStatus` returns one of these values: DISABLED, ENABLED, or MIXED

Note this status applies to the **entire** servo controller, so a very common status will be MIXED: some enabled and some disabled.

<i>**Before attempting to use these commands, read the section below called "Disabling Servos - Behavior".**  These methods follow a complex logic that requires careful attention.</i>

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki#FTC-Power-Monitoring]]</i><p>

## Disabling Servos (Java)

This section describes the Java version of the previous section's Blocks.

In Java, add this interface (like a class) to your import statements:

```java
import com.qualcomm.robotcore.hardware.ServoController;
```

Then declare a controller object, inside the OpMode class, with any name you prefer:

```java
private ServoController myControlHubServoController;
```

or, for example,

```java
private ServoController myExpansionHub2ServoController;
```

With your other hardware assignments, assign the servo controller to your object name:

```java
myControlHubServoController = hardwareMap.get(ServoController.class, "Control Hub");
```

or, for example, 

```java
myExpansionHub2ServoController = hardwareMap.get(ServoController.class, "Expansion Hub 2");
```

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki#FTC-Power-Monitoring]]</i><p>

Now you can call the methods to disable or enable its servos:

```java
myControlHubServoController.pwmDisable();
myControlHubServoController.pwmEnable();
```

or, for example:

```java
myExpansionHub2ServoController.pwmDisable();
myExpansionHub2ServoController.pwmEnable();
```

To store or read the servos' enabled status, declare a variable of this type:

```java
ServoController.PwmStatus myServoStatus;
```

Then store the status value of DISABLED, ENABLED or MIXED:

```java
myServoStatus = myControlHubServoController.getPwmStatus();
```

or, for example:

```java
myServoStatus = myExpansionHub2ServoController.getPwmStatus();
```

This status can also be displayed as Telemetry text.

<i>**Before attempting to use these commands, read the following section called "Disabling Servos - Behavior".**  These methods follow a complex logic that requires careful attention.</i>

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki#FTC-Power-Monitoring]]</i><p>

## Disabling Servos - Behavior

It has been rumored for years that disabling FTC servos (described above) "doesn't work".

Actually, these Blocks and Java commands operate in a **very particular way**, not as you might think from the method names and simplistic descriptions in the Tooltips (mouseover text) and Javadocs.

<p align="center">[[https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki/images/250-servo-tooltips.png]]</p>

<p align="center">[[https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki/images/260-Javadocs-servos.png]]</p>


**Calling `pwmDisable`** does fully de-energize or remove electrical power from all servos on that controller (zero Volts across the red- and black-coded pins), **until the next command to "set servo Position"**.  Upon that command:

- all servo ports, configured or not, receive +5V across the red- and black-coded pins

- only the commanded servo is no longer "disabled"; it moves and holds as directed

- the non-commanded servos remain "disabled" (without PWM signal, axle moves freely)

- `PwmStatus` changes from DISABLED to MIXED

Namely, the complete set of servos on that controller now contains a "mix" of enabled and disabled servos.  Note that the "disabled" servos might be **empty servo ports**.

Again, there is a distinction between "energized" (+5V supplied) and "enabled" (+5V and PWM signal).  When all are disabled and de-energized under `pwmDisable`, one command energizes all, but enables and moves only the commanded servo.

**Calling `pwmEnable`** is harder to characterize.  At that moment:

- all servo ports, configured or not, are **energized**: each receives +5V across its red- and black-coded pins

- a servo **does not** move to, or actively hold, a position, if it has not been commanded during the present working session (from any OpMode)

- a servo **does** move to and actively hold a position:

     1. if commanded in the same OpMode, or 

     2. if **previously** commanded during the present working session (from any OpMode) -- even without a "set servo Position" command in the current OpMode!  We'll call this a **"phantom" command**.

- `PwmStatus` is set to ENABLED, but **within 1 second** changes to MIXED, with or without a "set servo Position", except two scenarios described below.

The "mix" rationale may be based on **non-commanded** or **non-configured** servo ports being presumed **disabled**, perhaps from a previous state.

The only scenario where status remains ENABLED:

- all 6 servo ports are **configured** (with or without actual servos), **and**

- all 6 are **commanded** (present or phantom)

The only scenario where status changes to DISABLED:

- all 6 servo ports are **configured** (with or without actual servos), **and**

- all 6 are **non-commanded** (present or phantom)

**Bottom line:** your robot, with your arrangement of servos, requires extensive testing of these methods.  They do "work", using logic that takes into account **previous states** and **all servo ports** (occupied and empty).

This complex behavior **must be characterized** rather than generalized.  Test and document every scenario of your servos' use and history.  With this effort, you **can** disable unused servo ports and potentially free up extra power.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki#FTC-Power-Monitoring]]</i><p>

## Digital Servos

The above warnings are particularly important for **digital servos**, which may try to move to the **last commanded position** upon loss of PWM signal.  This is possible only if voltage is still applied across its red- and black-coded pins.

As described above, a **disabled** servo port may still be **energized**, allowing a digital servo to consume energy as it tries to move to and hold a position -- **potentially at stall**.

Also, the REV [Servo Power Module](https://www.revrobotics.com/rev-11-1144/) (SPM) provides its 6.0V to all servo ports **at all times**.  The FTC SDK provides no methods for de-energizing the SPM output ports.

<i>Not surprisingly, it is common for FTC teams to burn out (expensive) digital servos on the SPM.  The behaviors described in this article may help explain how this can happen.</i>

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki#FTC-Power-Monitoring]]</i><p>

## Disable One Servo - Introduction

The FTC SDK provides the ability (in Java) to Disable or Enable a **single servo**. 

<i>To make this available in FTC Blocks, you can easily make **custom myBlocks** using OnBot Java.  Learn more at [**this tutorial**](http://ftc-docs.firstinspires.org/programming_resources/shared/myblocks/index.html).</i>

As noted above, Disabled does not mean "de-energized".  A servo port may have +5V across its red- and black-coded pins, but have no PWM command and thus does not move to or hold a position.

Warning: the [**Javadocs**](https://javadoc.io/static/org.firstinspires.ftc/RobotCore/8.1.1/index.html?overview-summary.html) uses single-servo language that is **not the same** as for multiple servos.

<p align="center">[[https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki/images/280-Javadocs-one-servo.png]]</p>

The term "energize the PWM" does not mean "energize the port" or "only provide +5V".  It means "provide a PWM signal", for which we are using the term Enable.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki#FTC-Power-Monitoring]]</i><p>

## Disable One Servo - Java


In Java, add this class to your import statements:

```java
import com.qualcomm.robotcore.hardware.ServoImplEx;
```

Then declare a servo object, inside the OpMode class, with any name you prefer:

```java
private ServoImplEx myTestServo;
```

With your other hardware assignments, assign the servo controller to your object name:

```java
myTestServo = hardwareMap.get(ServoImplEx.class, "claw");
```
Now you can call the methods to disable or enable that particular servo:

```java
myTestServo.setPwmDisable();
myTestServo.setPwmEnable();
```

To store that servo's enabled status, declare and use a variable of this type:

```java
boolean isMyTestServoEnabled;
isMyTestServoEnabled = myTestServo.isPwmEnabled();
```

This status (True or False) can also be displayed as Telemetry text.

<i>**Before attempting to use these commands, read the following section called "Disable One Servo - Behavior".**  These methods follow a particular logic that requires careful attention.</i>


<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki#FTC-Power-Monitoring]]</i><p>

## Disable One Servo - Behavior

This `ServoImplEx` class can provide the basic expected behavior.  With multiple servos under active command, each can be independently disabled without disabling the remaining active servos.  Each can also be re-enabled, without re-enabling other disabled servos.  

Other aspects of this class' behavior deserve some description, as follows.

At the start of an OpMode containing no servo command and no calls to `setPwmEnable()`, every servo port begins and remains de-energized and has a default status of Disabled.  Namely, `isPwmEnabled()` returns `false`.

Calling `setPwmDisable()` has no effect at this point.

Then calling `setPwmEnable()`, there are two scenarios:

1. If the servo **was not previously commanded** during the present work session (from any OpMode), its status briefly changes to Enabled (boolean returns `true`), but that servo port remains de-energized.  Within 1 second, the status reverts to Disabled, presumably because that port has not yet received any command.

2. However, if a servo **was previously commanded** during the present work session (from any OpMode), all ports (configured or not) are energized, and that servo moves to and holds that previous position -- again, without a "set servo Position" command in the current OpMode!  We call this a **"phantom" command**.  Now that port's status changes to and remains Enabled.

Then calling `setPwmDisable()` again for that same servo port, its status changes to Disabled and **all servo ports are de-energized**.  On one hand, this is unexpected for a **single-servo** disable method.  On the other hand, this call simply returns the servo controller to its previous state, where all ports were de-energized.

The above cycle can be repeated, with the same results.

Now consider actually commanding the servo at OpMode Start -- a good practice in most cases.  It does move, and its default status is now Enabled.  All the other ports are **energized**, with status Disabled (if configured).  Again, "energized" does not mean Enabled.

Then calling `setPwmDisable()` for that servo port, its status changes to Disabled and **all servo ports are de-energized**.  Again, this is unexpected for a **single-servo** disable method.  Now this call is **not** returning the servo controller to its previous state, where all ports were energized.

**Bottom line:** your servo arrangement and usage require extensive testing of these methods. 
The behavior of this class **must be characterized** rather than generalized.  Test and document every scenario of your servos' use and history.  With this effort, you **can** disable individual servo ports and potentially free up extra power.

The section above called [["Digital Servos"|https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki#Digital-Servos]] warns about movement and stall dangers, when a servo port is Disabled but still energized.  Note that the REV Servo Power Module's ports are always energized.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki#FTC-Power-Monitoring]]</i><p>

## Current Limits

Teams may believe an FTC robot can routinely handle up to 20 Amps overall, since the **battery's fuse** is rated at 20 Amps.

Certainly not!  The fuse offers human safety, in case of a **short circuit**.  For example, if the red and black wires are allowed to touch, or a stripped power wire is shorted to ground.   With near-zero Resistance, the Current (I = V / R) spikes dangerously (towards "infinity").

<p align="center">[[https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki/images/300-battery-fuse.png]]</p>

Serious issues can arise with total current draw far below 20 Amps -- that's 240 Watts (nominal) of power consumption.  Limits exist at the component level, throughout the FTC control system, varying with:
- **peak** power draw
- **duration** and cycling
- other conditions, including **heat** buildup

Exceeding these limits can burn out motors and servos, and cause permanent damage to the REV Control Hub and Expansion Hub, overcoming their internal protections.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki#FTC-Power-Monitoring]]</i><p>

## Summary

This article described FTC programming features to monitor the robot's electrical load.

**Robot power consumption** deserves more attention, with the growing popularity of low-geared drive motors, holonomic wheels, high-torque servos, and generally reaching for peak hardware performance.

The SDK's servo power features follow logic that requires careful **testing and characterization**.  Special risks may exist for users of **digital servos** and the REV Servo Power Module.

This article barely touches the larger topic of FTC power management.  But now you have some tools to begin learning more about your robot and **avoiding electrical overload**, disconnects, slow response, robot damage, and general loss of control.

Beyond avoiding overload and fruitless troubleshooting, you can manage and **optimize robot performance**, by demanding all the output your devices can safely provide, when needed.

<i>Scroll down for sections on optional SDK features: Total Current, Servo Bus Current, and Alternate Interfaces.</i>

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki#FTC-Power-Monitoring]]</i><p>

=================

<i>Questions, comments and corrections to westsiderobotics@verizon.net</i>

.

.

.

.

=================

## <i>Total Current</i>

The FTC SDK does provide a Java method for reading the **overall current draw** of the robot.  It has limitations (described below), and so is placed here **separate from** the main article above.  Brave readers: continue.

Place the following lines of code in your program, each in its appropriate section:

```java
import com.qualcomm.hardware.lynx.LynxModule;

LynxModule myRevHub; 
double totalCurrent;  

myRevHub = hardwareMap.get(LynxModule.class, "Control Hub");

totalCurrent = myRevHub.getCurrent(CurrentUnit.AMPS); 
```

Use any other names you prefer, instead of `myRevHub` and `totalCurrent`.  Also, `Control Hub` can be replaced with the configured name of an Expansion Hub.

To make this available in FTC Blocks, you can easily make a **custom myBlock** using OnBot Java.  Learn more at [**this tutorial**](http://ftc-docs.firstinspires.org/programming_resources/shared/myblocks/index.html).

<i>Side notes: "Lynx Module" refers to the circuit board of a REV Expansion Hub.  Remember that each REV Control Hub contains a built-in Expansion Hub.  So, the above method provides the total current for either type of REV Hub.  Internally, this value is called `BATTERY_CURRENT`.</i>

This method gives **current values that are repeatable**, but should not be used directly without further study.  FTC electrical measurements are complicated by the use of **Pulse Width Modulation (PWM)** for servos and DC motors.  Under PWM, full power is applied to the device for **short timed periods**, creating the effect of constant partial power.

<p align="center">[[https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki/images/400-Pulse-Width-Modulation.png]]</p>

The Lynx `getCurrent()` method provides values that don't exactly agree with readings from an in-line ammeter (current meter), and often are significantly below the sum of individual device currents.  These differences may relate to the PWM "square wave" timing, varying internal algorithms, and/or Lynx firmware behavior.

As with the servo disabling features above, extensive testing with your specific hardware configuration may allow **characterization** of `getCurrent()`, in your efforts to manage robot power consumption.  Consider the Datalogging example, further below.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki#FTC-Power-Monitoring]]</i><p>

## <i>Servo Bus Current</i>

For **very brave** readers, we now describe a method providing the **total current of the Servo Bus** -- namely all 6 servo ports on a REV Control Hub or Expansion Hub.

This capability is **not documented in the [**FTC API**](https://javadoc.io/doc/org.firstinspires.ftc) (Javadocs)**.  This method does give current values that respond to servo load, but should not be used directly without further study.

Place the following lines of code in your Java program, each in its appropriate section:

```java
import com.qualcomm.hardware.lynx.LynxModule;
import com.qualcomm.hardware.lynx.commands.core.LynxGetADCCommand;
import com.qualcomm.hardware.lynx.commands.core.LynxGetADCResponse;
import com.qualcomm.hardware.lynx.LynxNackException;

LynxModule myRevHub;    
LynxGetADCCommand.Channel servoChannel;
LynxGetADCCommand servoCommand;
LynxGetADCResponse servoResponse;
double servoBusCurrent; 

myRevHub = hardwareMap.get(LynxModule.class, "Control Hub");
servoBusCurrent = getServoBusCurrent();

double getServoBusCurrent()
    {
        servoChannel = LynxGetADCCommand.Channel.SERVO_CURRENT;
        servoCommand = new LynxGetADCCommand(myRevHub, servoChannel, LynxGetADCCommand.Mode.ENGINEERING);
        try
        {
            servoResponse = servoCommand.sendReceive();
            return servoResponse.getValue() / 1000.0;    // return value in Amps
        }
        catch (InterruptedException | RuntimeException | LynxNackException e)
        {
        }
        return 999;
    } 
```

Use any other names you prefer, instead of `getServoBusCurrent`, `servoBusCurrent` and `myRevHub`.  Also, `Control Hub` can be replaced with the configured name of an Expansion Hub.

To make this available in FTC Blocks, you can easily make a **custom myBlock** using OnBot Java.  Learn more at [**this tutorial**](http://ftc-docs.firstinspires.org/programming_resources/shared/myblocks/index.html).

This `getServoBusCurrent()` method provides values that can jump between low and high, as if sampling a PWM-type power line.  The peak values do increase with servo load, but are significantly higher than readings from in-line ammeters (current meters).  These differences and intermittent behavior may relate to the PWM "square wave" timing, varying internal algorithms, and/or Lynx firmware behavior.

Extensive testing with your specific hardware configuration may allow **characterization** of `getServoBusCurrent()`, in your efforts to manage robot power consumption.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki#FTC-Power-Monitoring]]</i><p>

## Servo Current Datalog Example

As noted far above, **Datalogging** is a powerful tool for evaluation, and easy to implement in FTC.  More information is available at [**this tutorial**](https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Datalogging).

For example, here's a datalog chart of servo bus current, with a single conventional servo running against a cushioned stop:

<p align="center">[[https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki/images/420-Servo-current-chart.png]]</p>

The servo was commanded from position 0 to position 1, in increments of 0.1, each with 250 current readings.  Each yellow mark indicates a fresh `setPosition()` command to the next increment.

This programmed loop ran very fast, with the entire sequence lasting only 4 seconds.  The servo arm reaches the stop and stalls, at about position 0.4.

The chart's Lynx/SDK values (vertical axis, in Amps) seem "too high", compared to an ammeter's peak current reading (1.1 Amps) which roughly agrees with the manufacturer's rated stall current.

For the first few (unobstructed) increments,

- the initial **intermittent** values reflect the PWM nature of servo actuation, including on the power line

- the drop to steady near-zero Amps indicates the servo arm reached the target position

Upon hitting the stop, the servo cannot reach its target position, and applies 100% duty cycle (no drops to zero).  The subsequent slight decline in peak current may reflect increasing temperature as the servo continues to work at stall.

<i>Note: an in-line ammeter can be helpful, but does affect SDK readings of servo current -- possibly due to its placement on the "low" (ground) power line.  The 2022-2023 POWERPLAY Game Manual 1 (RE12) states that voltage and current sensors are allowed, **except** at the output port of a motor or servo controller (for competition).</i>

<!-- 
This text does not appear at the published wiki.

Philbot 3-9-2023 Discord
"With the ammeter in the ground wire, when there is a large current it is actually raising the ground potential at the servo (by the voltage drop across the ammeter current sense resistor).  If this voltage drop becomes significant it may effect how the servo perceives the voltage level on the PWM (input control signal) wire, which may actually cause it to act differently than expected.   Moving the ammeter to the +V supply would just drop the supply voltage a bit without effecting the PWM logic levels."

Westside:

Could not get results from an ammeter on the high line.

1. I tried a combo voltmeter/ammeter which has an extra wire to high (for voltage) and no place to connect the meter's thin black wire (afraid to connect it to servo low power since it's internally connected to thick black wire which is now high).  So that meter was essentially unpowered, but did allow the high line to function, and actually gave the best datalog graph yet.  See below.

2. Then tried the ammeter-only, now with independent power, not the usual shared power.  This allowed the ammeter to work, but would not allow the high line to operate (for running a servo anyway).  So the OpMode would not move the servo.

-->


By studying such datalogs, your team could:

- design mechanisms that avoid servo stall

- optimize the design of grabbers and cushioning

- develop OpModes that detect and react to potential servo overload

- manage and optimize overall robot power consumption

<i>Tip: use [**ADB**](https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Datalogging-Part-3,-RC-File-Transfer#wireless-adb---set-up) to wirelessly transfer datalog files from the Control Hub (or RC phone) to your computer, for fast evaluation.</i>


<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki#FTC-Power-Monitoring]]</i><p>


## <i>Alternate Interfaces</i>

The following three sections are (very) optional. They are added here only for completeness, for those who may notice the FTC [**Javadocs**](https://javadoc.io/static/org.firstinspires.ftc/RobotCore/8.1.1/index.html?overview-summary.html)  mention other SDK features relating to motor and servo power.

These sections don't discuss tested behaviors.  The above descriptions may or may not apply here; do your own validation.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki#FTC-Power-Monitoring]]</i><p>

## <i>Motor Current (alternate)</i>

This section is optional, since you typically know the **configured name** of each motor, and prefer to address each motor by that name.

But suppose you didn't.  The FTC SDK allows programming at the level of the **motor controller**, rather than a single motor.

<i>Why might you not know the motor names?  Perhaps your code is supporting multiple teams using different configuration files.  The motor ports are the same, but device names are different.</i>

In Java, add this interface:

```java
import com.qualcomm.robotcore.hardware.DcMotorControllerEx;
```

Again, "Ex" means **extended**; this interface adds many methods not included in the basic interface `DcMotorController`.  These include the 4 motor-current methods described in the main article.

Then declare a motor controller object  of this type, inside the OpMode class, with any name you prefer:

```java
private DcMotorControllerEx myMotorController;
```

With your other hardware assignments, assign the motor controller to your object name:

```java
myMotorController = hardwareMap.get(DcMotorControllerEx.class, "Control Hub");
```

or, for example, 

```java
myMotorController = hardwareMap.get(DcMotorControllerEx.class, "Expansion Hub 2");
```

Now you can create a variable to store a motor's current draw:

```java
double testMotorCurrent;
```

Under this interface, you **don't use specific motor object names** when calling the current methods.  Instead you specify the **motor port number** on the REV Control Hub or Expansion Hub.

```java
testMotorCurrent = myMotorController.getMotorCurrent(0, CurrentUnit.AMPS);
```

Here the **motor port 0** was specified, as the first parameter, of type `int` (integer).

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki#FTC-Power-Monitoring]]</i><p>

## <i>Disable One Servo (alternate)</i>

This section is optional, since you typically know the **configured name** of each servo, and prefer to address each servo by that name.

But suppose you didn't.  The FTC SDK allows single-servo control at the level of the **servo controller**, using the servo's port number instead of its name.

<i>Why might you not know the servo names?  Perhaps your code is supporting multiple teams using different configuration files.  The servo ports are the same, but device names are different.</i>

In Java, add this interface:

```java
import com.qualcomm.robotcore.hardware.ServoControllerEx;
```

Again, "Ex" means **extended**; this interface adds methods not included in the basic interface `ServoController`.  These include the 3 servo-disabling methods described in the main article.

Then declare a servo controller object  of this type, inside the OpMode class, with any name you prefer:

```java
private ServoControllerEx myServoController;
```

With your other hardware assignments, assign the servo controller to your object name:

```java
myServoController = hardwareMap.get(ServoControllerEx.class, "Control Hub");
```

or, for example, 

```java
myServoController = hardwareMap.get(ServoControllerEx.class, "Expansion Hub 2");
```

Under this interface, you **don't use specific servo object names** when calling the  disabling methods.  Instead you specify the **servo port number** on the REV Control Hub or Expansion Hub.

```java
myServoController.setServoPwmDisable​(0);
myServoController.setServoPwmEnable​(0);
```

Here the **servo port 0** was specified, as the only parameter, of type `int` (integer).

To store that servo's enabled status, declare and use a variable of this type:

```java
boolean isMyTestServoEnabled;
isMyTestServoEnabled = myServoController.isServoPwmEnabled(0);
```

This status (True or False) can also be displayed as Telemetry text.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki#FTC-Power-Monitoring]]</i><p>

## <i>Type Casting</i>

This section is for Java nerds only.  You've been warned.

If you were unable or unwilling to change your original motor declaration from its baseline interface `DcMotor`, you could have done this:

```java
testMotorCurrent = ((DcMotorEx) myTestMotor).getCurrent(CurrentUnit.AMPS);
```

The `(DcMotorEx)` expression temporarily redefines, or "casts", myTestMotor as type `DcMotorEx`.  The motor was previously declared as type `DcMotor`. 
 This **type cast** allows one-time access to the extended method `getCurrent()`.

<i>For historical FTC reasons, type casting was once recommended, as noted in this [Javadoc](https://javadoc.io/static/org.firstinspires.ftc/RobotCore/8.1.1/index.html?overview-summary.html) comment, now outdated:</i>

> <i>"The **DcMotorEx interface** is typically used as a second interface on an object whose primary interface is DcMotor. To access it, cast your DcMotor object to DcMotorEx."</i>

In FTC Blocks, the `Export to Java` option still follows this type cast approach.

The same type cast option exists for the alternate interfaces discussed in the two previous sections:

- `DcMotorController` and `DcMotorControllerEx`

- `ServoController` and `ServoControllerEx`

**Summary:** if you plan to use a method from an extended FTC interface or class, go ahead and declare the object as extended.  There's no need or preference to type cast, and your code will be simpler.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Power-Monitoring/wiki#FTC-Power-Monitoring]]</i><p>

================

<i>Questions, comments and corrections to westsiderobotics@verizon.net</i>

.

<!-- 
This text does not appear at the published wiki.

Noah said: to turn off a single servo, cast to PwmControl to use its methods, and/or extend it to Servo and CRServo.  "PwmControl" is an interface, for which the SDK provides ServoImplEx which supports both the Servo and the PwmControl interfaces.

The SDK says "PwmControl is thus found as a second interface on servo objects whose primary interface is Servo or CRServo when the underlying servo controller hardware supports this fine-grained control (not all servo controllers provide such control). To access the PwmControl interface, cast your Servo or CRServo object to PwmControl; however, it is usually prudent to first test whether the cast will succeed by testing using instanceof."

Perhaps casting to the interface would behave differently than using ServoImplEx, which is described above in this article.  But the above comment seems to be from the era of Modern Robotics controllers coexisting with the new REV Expansion Hub.

The comment is also a reminder that CRServoImplEx exists, and could perhaps be added to this article.

The casting option probably works the same way as the DcMotor casting described in the final section.  Thus it could be added to the bullet points there, perhaps as "Servo and ServoImplEx", and "CRServo and CRServoImplEx".

-->
