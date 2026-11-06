# Flight Rudder & Anti-Torque Pedal System

When using your pedals for flight simulation (such as Microsoft Flight Simulator, DCS World, X-Plane, or IL-2 Sturmovik), you can link two pedals wirelessly to function as an interconnected flight rudder or helicopter anti-torque pedal system.

Instead of operating as independent racing pedals, the pedals synchronize over high-speed ESP-NOW wireless communication to simulate real-world aircraft kinematics and force feedback dynamics.

> [!NOTE]
> Rudder capability operates via [[Wireless-setup]] and requires pedals paired to an ESP32-S3 Wireless Bridge. For 3-pedal rigs, the system defaults to using the **Throttle + Clutch** as the rudder pedal pair.

---

# 1. Fundamental Flight Kinematics

In real-world aircraft, rudder and anti-torque pedals are physically interconnected by push-pull rods, torque tubes, or cables:

```text
                      [ Aircraft Yaw Axis / Rudder Surface ]
                                         ▲
                                         │  (Push-Pull Linkage / Cable / Fly-By-Wire)
                                         │
            [ Left Pedal ] ───► ───[ Pivot ]─── ◄─── [ Right Pedal ]
              (Push Forward)                         (Retracts Aft)
```

* **Anti-Symmetric Push-Pull Motion**: Pushing the left pedal forward forces the right pedal backward by the exact same distance:
  $$\Delta x_{\text{right}} = -\Delta x_{\text{left}}$$
* **Center Calibration**: When rudder mode is activated, both pedals reset their neutral position to **50% of physical travel**, providing full forward and aft deflection range.
* **Rigid Mutual Lock**: Attempting to push both pedals forward at the same time is opposed by a solid virtual resistance barrier, accurately mimicking the mechanical teeter-totter linkage of real cockpits.

---

# 2. Supported Flight Modes

The SimHub DIY FFB Pedal plugin provides three distinct flight dynamics modes:

### Mode 0: Airplane (Fixed-Wing) Mode
Designed for general aviation, commercial airliners, and fighter jets.

<img src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/develop/docs/media/images/plugin_rudder_mode_airplane_0.png" width="750">

* **Aerodynamic Self-Centering**: A symmetrical bipolar spring return curve centers the pedals when feet are relaxed.
* **Airspeed Q-Feel Scaling**: Pedal stiffness dynamically scales with simulator indicated airspeed ($q = \frac{1}{2}\rho V^2$). Pedals feel light and compliant at taxi speeds and progressively stiffer at high cruising airspeeds.
* **Adjustable Parameters**: Center deadzone, maximum travel, progressive force curves, and aerodynamic trim offsets.

---

### Mode 1: Helicopter (Anti-Torque) Mode
Designed for rotary-wing aircraft (e.g. Robinson R22/R44, Bell 206, UH-60, H145).

<img src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/develop/docs/media/images/plugin_rudder_mode_helicopter_0.png" width="750">

* **Non-Centering Position Hold ($K_{\text{spring}} = 0\text{ N}$)**: In a real helicopter, counteracting main rotor torque in hover requires continuous offset pedal input. Therefore, anti-torque pedals **do not snap back to center**.
* **Friction Clamping & Hydraulic Damping**: Adjustable mechanical friction and viscous damping keep the pedals locked in their last position when pressure is released, allowing effortless pedal trims during prolonged hover.

---

### Mode 2: Airplane with Toe Brake Mode
Designed for aircraft featuring differential wheel brakes:

* **In Flight**: Pedals operate with standard push-pull yaw steering (X-axis).
* **On Ground / Braking**: Pressing or holding a mapped button or steering wheel paddle smoothly transitions the pedals into independent differential toe brakes (Y and Z axes) for steering and braking during taxi.

---

# 3. Setup & Configuration

### Enabling Rudder Mode in SimHub
1. Open SimHub and navigate to the **DIY FFB Pedal** plugin.
2. Select the **Rudder** tab from the top navigation.
3. Select your desired mode from the **Rudder Mode Selector** dropdown:
   * `Airplane`
   * `Helicopter`
   * `Airplane with Toe Brake`
4. Toggle **Enable Rudder** to ON.
5. The pedals will wirelessly synchronize, adjust their zero points to 50% travel, and load the corresponding flight admittance profile.

---

### Mapping Toe Brake Controls (For Mode 2)
To switch between flight rudder and differential toe brakes on the fly:
1. In SimHub, navigate to **Controls and events** in the left sidebar.
2. Under **Input mapping**, add a new trigger and press your preferred HOTAS button, paddle shifter, or key.
3. Bind the action to **`Toggle Toe Brake Mode`** or **`Hold for Toe Brake Mode`**.
4. In the simulator, map the **Y-axis** to Left Toe Brake and **Z-axis** to Right Toe Brake.

---

# 4. Joystick Axes Mapping

When Rudder is enabled, the ESP32-S3 Wireless Bridge outputs standard DirectInput joystick axes recognized by all major flight simulators:

| Axis | Aircraft Function | Notes |
| ----:|:----------------- |:----- |
| **X** | **Rudder (Yaw)** | Combined differential push-pull axis (Mode 0 & Mode 1) |
| **Y** | **Left Toe Brake** | Independent left wheel braking axis (Mode 2) |
| **Z** | **Right Toe Brake** | Independent right wheel braking axis (Mode 2) |

---

# 5. Tactile Telemetry Cueing

The plugin extracts real-time flight physics from the simulator to inject tactile cues directly through the pedal motors:
* **Ground Roll & Runway Rumble**: High-frequency surface texture vibrations while taxiing, taking off, or landing.
* **Stall Buffeting & Transonic Shudder**: Low-frequency shaking indicating rudder airflow separation or aerodynamic stall.
* **Helicopter ETL Shudder**: Distinctive 14–22 Hz rotor wake vibration during transition into Effective Translational Lift ($16\text{--}24\text{ kts}$).
