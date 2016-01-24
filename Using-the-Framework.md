# Using the Framework
## Creating a Robot
Create a new class and have it extend RobotHardware. <br>
This is an abstract class so it should have methods that are required to be overridden.<br>

```java
public class RobotHardwareTutorial extends RobotHardware
{
    @Override
    public abstract void initialize()
    {
    }

    @Override
    public abstract void teleop()
    {
    }
    @Override
    public abstract void addAutons()
    {
    }

    @Override
    public abstract String getName()
    {
    }
}
```
Each method is pretty self explanatory. <br>
getName() is used for displaying the name to the smartdashboard.<br>
addAutons() is for creating autonomous strategies. See [Creating Auton Strategies](#creating-auton-strategies).<br>
<br>
You can also optionally override logSmartDashboard() to log data to the SmartDashboard. Make sure to call the super() function. <br>

```java 
@Override
public void logSmartDashboard()
{
    //Your Smartdashboard code here
    super.logSmartDashboard();
}
```
<br>
If you want to add a camera, simply override the usesCamera() method.

```java
@Override
public boolean usesCamera()
{
    return true;
}
```
<br>
## Creating Auton Strategies
//To be added soon.

Any other help can be found below:<br>
[WPILib Javadoc](http://first.wpi.edu/FRC/roborio/release/docs/java/) <br>
[WPILib Tutorials](http://wpilib.screenstepsive.com/s/4485)




