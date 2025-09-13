# FTC Projectile Launch Guide: Calculating Trajectory

## The Physics Behind the Throw

Calculating the trajectory to launch a projectile from a robot into a goal is a classic physics problem. The path of the projectile follows a curved, parabolic arc, which is governed by two independent components:

1. **Horizontal Motion:** Once the projectile leaves the robot, it travels horizontally at a constant velocity (ignoring air resistance).

2. **Vertical Motion:** The projectile is constantly accelerated downwards by gravity. Its vertical speed decreases as it goes up, becomes zero at its peak, and then increases as it comes down.

To score consistently, you need to find the right combination of initial launch speed and launch angle for your robot's mechanism.

## Trajectory Reference Diagram
![LaunchingDiagram](https://github.com/user-attachments/assets/d1e33687-51a2-426a-a3f0-ed0b013f0e30)

* **v₀:** Initial Velocity (the speed of the projectile as it is launched)

* **θ:** Launch Angle (the angle of the launch relative to the horizontal)

* **d:** Horizontal Distance (from the robot to the goal)

* **h:** Vertical Height (of the goal's entry point relative to the launch point)

### **Key Variables You Need**

Before calculating, you need to measure a few things on the competition field:

* **`d` (Horizontal Distance):** The distance from your robot's launch point to the base of the goal.

* **`h` (Vertical Height):** The height difference between the launch point and the opening of the goal.

* **`v₀` (Initial Velocity):** The speed at which your robot launches the projectile. This is a key value you'll need to determine through testing and prototyping.

* **`θ` (Launch Angle):** The angle your launching mechanism is set to, relative to the horizontal.

* **`g` (Acceleration due to Gravity):** A constant, approximately **9.8 m/s²** (or **32.2 ft/s²**).

### **The Equations of Motion**

The projectile's initial launch velocity (`v₀`) is broken down into horizontal (`v₀x`) and vertical (`v₀y`) components:

* Horizontal Velocity Component: `v₀x = v₀ * cos(θ)`

* Vertical Velocity Component: `v₀y = v₀ * sin(θ)`

The position of the projectile at any time `t` is given by:

1. **Horizontal Position (`x`):**
   `x = (v₀ * cos(θ)) * t`

2. **Vertical Position (`y`):**
   `y = (v₀ * sin(θ)) * t - (0.5 * g * t²)`

### **How to Calculate the Trajectory**

Let's say your goal is to find the right **launch angle (`θ`)** for a known **launch speed (`v₀`)**.

**Step 1: Solve for Time (`t`)**
Use the horizontal equation to find the time it takes to travel the distance `d` to the goal.

`t = d / (v₀ * cos(θ))`

**Step 2: Substitute Time into the Vertical Equation**
Substitute this expression for `t` into the vertical equation. We want the projectile's vertical position (`y`) to equal the goal's height (`h`) at this time.

`h = (v₀ * sin(θ) * [d / (v₀ * cos(θ))]) - (0.5 * g * [d / (v₀ * cos(θ))]²)`

**Step 3: Simplify to the Trajectory Equation**
This simplifies down to the final trajectory equation, which relates all the key variables:

**`h = d * tan(θ) - (g * d²) / (2 * v₀² * cos²(θ))`**

### **Example Calculation**

Let's assume:

* The goal is **3 meters** away (`d = 3 m`).

* The goal is **1 meter** above your launch point (`h = 1 m`).

* Your robot launches the projectile at **7 m/s** (`v₀ = 7 m/s`).

* Gravity is `g = 9.8 m/s²`.

Plugging this into the trajectory equation and solving for `θ` would give you the required launch angle(s). For a given speed, there are often two possible angles: a lower, direct path and a higher, arcing path. Solving the equation often requires a calculator or software, but it allows you to precisely determine the angle your robot needs.

### **Important Consideration: Air Resistance**

In the real world, air resistance will slow the projectile, causing its actual range and height to be slightly shorter than the ideal calculation. For FTC game elements, this effect might be minor over short distances, but it's important to be aware of. You may need to slightly increase your launch speed or angle to compensate during physical testing.
            