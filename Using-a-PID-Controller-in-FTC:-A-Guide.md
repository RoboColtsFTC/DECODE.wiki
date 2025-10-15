# Using a PID Controller in FTC: A Guide

A PID controller in FIRST Tech Challenge (FTC) is a powerful tool for making your robot's movements precise, repeatable, and smooth. It's a control loop feedback mechanism that continuously calculates the difference between a desired setpoint (like a target motor position or velocity) and the actual measured value, and then applies a correction to minimize that difference. Think of it like the cruise control in a car, which constantly adjusts the engine power to maintain a steady speed on hills and flat ground.

This guide will walk you through the what, why, and how of using PID controllers on your FTC robot.

### Understanding the "PID" in PID Controller

A PID controller is made up of three components, each playing a crucial role in achieving accurate control. The final output is a sum of the contributions from these three parts.

* **P for Proportional:** This is the primary driving force. It looks at the **current error**—the difference between your target and current state—and applies a correction that is proportional to the size of the error. The **Kp** (proportional gain) constant determines how aggressively the controller reacts.
* **I for Integral:** This component addresses the **accumulated error** over time. If the proportional term alone isn't enough to reach the target (perhaps due to friction), the integral term will gradually increase the output to overcome this "steady-state error." The **Ki** (integral gain) constant controls how much the past error influences the current correction.
* **D for Derivative:** This component looks at the **rate of change of the error**. It acts as a damper, predicting future error and slowing down the response as the system approaches the target. This helps to reduce overshoot and oscillations. The **Kd** (derivative gain) constant determines how much the controller resists rapid changes.

The final output of the PID controller is calculated with the following formula:

$$
\text{Output} = (K_p \times \text{error}) + (K_i \times \int \text{error} \, dt) + (K_d \times \frac{d\text{error}}{dt})
$$

### Why Use a PID Controller in FTC?

In FTC, you'll find PID controllers invaluable for a variety of tasks that require precision and consistency:

* **Autonomous Driving:** Accurately driving a specific distance or turning a precise angle.
* **Arm and Lift Control:** Moving an arm or lift to a specific height without overshooting.
* **Shooter Wheel Velocity Control:** Maintaining a constant speed on a flywheel for consistent shooting.
* **Turret Control:** Rotating a turret to a specific angle to aim at a target.

### Implementing a PID Controller in Your FTC Code

#### Relevant Libraries

* **[FTCLib](https://docs.ftclib.org/ftclib/features/controllers):** A popular, feature-rich library that includes robust PIDF (PID + Feedforward) controllers.
* **[Road Runner](https://learnroadrunner.com/):** A sophisticated motion planning library that uses PID and feedforward control internally for highly accurate autonomous movements.

#### Example using FTCLib

Here is how you might control a motor's position (like an arm) using FTCLib's `PIDFController`.

```java
// Import necessary classes from FTCLib and the SDK
import com.arcrobotics.ftclib.controller.PIDFController;
import com.qualcomm.robotcore.hardware.DcMotor;
import com.qualcomm.robotcore.hardware.HardwareMap;

// Inside your OpMode or a custom class...

// 1. Declare the controller and motor
private PIDFController pidfController;
private DcMotor armMotor;

// PIDF coefficients (these must be tuned for your specific robot)
public static double kP = 0.005, kI = 0.0, kD = 0.0001, kF = 0.0;
public static int targetPosition = 1000; // Target encoder count

// 2. Initialize in your init() or runOpMode() method
// hardwareMap would be passed in from the OpMode
public void init(HardwareMap hardwareMap) {
    pidfController = new PIDFController(kP, kI, kD, kF);
    armMotor = hardwareMap.get(DcMotor.class, "armMotor");
    armMotor.setMode(DcMotor.RunMode.STOP_AND_RESET_ENCODER);
    armMotor.setMode(DcMotor.RunMode.RUN_WITHOUT_ENCODER); // Important for manual PID
}

// 3. Use the controller in your main loop
public void loop() {
    // Set the target for the controller
    pidfController.setSetPoint(targetPosition);
    
    // Get the current position of the motor
    int currentPosition = armMotor.getCurrentPosition();
    
    // Calculate the power needed to reach the target
    double output = pidfController.calculate(currentPosition);
    
    // Apply the calculated power to the motor
    armMotor.setPower(output);
}
```

### Tuning Your PID Controller: The Key to Success

Tuning is the process of finding the optimal `Kp`, `Ki`, `Kd`, and `Kf` values for your specific mechanism.

#### Helpful Tuning Tools

* **[FTC Dashboard](https://acmerobotics.github.io/ftc-dashboard/):** This is an invaluable web-based tool that allows you to graph values in real-time and adjust your PID gains on the fly without restarting your OpMode.

### Road Runner: Combining Feedforward and PID

Road Runner's power comes from a control strategy that combines **feedforward control** with a **PID feedback controller**. You don't typically create a manual PID loop like the example above when using Road Runner for your drivetrain. Instead, the PID control is an integrated part of its trajectory following system.

* **Feedforward Control** is *proactive*. It uses a physics-based model of your robot to *predict* the power needed to achieve a desired velocity and acceleration.
* **PID Control** is *reactive*. It measures the robot's actual position, compares it to the desired position, and calculates a *correctional* power.

The final power sent to the motors is the **sum of the feedforward power and the PID correction power**.

$$
\text{Final Power} = \text{Feedforward Output} + \text{PID Output}
$$

You tune these PID values through Road Runner's specialized tuning OpModes (e.g., `DriveVelocityPIDTuner`), and then Road Runner applies them automatically during autonomous paths.

#### Example using Road Runner

This example shows how to execute a trajectory in an Autonomous OpMode. The `.followTrajectory()` method automatically uses Road Runner's internal, tuned PID controllers to ensure the robot follows the path accurately.

```java
// Import necessary Road Runner and FTC SDK classes
import com.acmerobotics.roadrunner.geometry.Pose2d;
import com.acmerobotics.roadrunner.trajectory.Trajectory;
import com.qualcomm.robotcore.eventloop.opmode.Autonomous;
import com.qualcomm.robotcore.eventloop.opmode.LinearOpMode;
// Make sure you import your robot's specific drive class
import org.firstinspires.ftc.teamcode.drive.SampleMecanumDrive;

@Autonomous(group = "drive")
public class RoadRunnerExample extends LinearOpMode {
    @Override
    public void runOpMode() {
        // 1. Initialize your robot's drive class
        SampleMecanumDrive drive = new SampleMecanumDrive(hardwareMap);

        waitForStart();

        if (isStopRequested()) return;

        // 2. Build a trajectory
        // This simple trajectory moves the robot forward 30 inches
        Trajectory myTrajectory = drive.trajectoryBuilder(new Pose2d())
                .forward(30)
                .build();

        // 3. Command the robot to follow the trajectory
        // Road Runner's internal PID controllers will handle the rest
        drive.followTrajectory(myTrajectory);
        
        // You can chain multiple trajectories
        Trajectory secondTrajectory = drive.trajectoryBuilder(myTrajectory.end())
                .strafeRight(15)
                .build();
        
        drive.followTrajectory(secondTrajectory);
    }
}
```
            