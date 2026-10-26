
# Team 6 – Battle Robot
## Product Architecture Worksheet

**Robot Design:** Four-Wheel Drive Pusher-Cum-Vertical-Spinner Battle Robot

**Maximum Dimensions:** 1.5 ft × 1.5 ft × 1.5 ft  
**Weight Limit:** 3 kg  
**Target Budget:** ₹20,000  
**Chassis and Wedge Materials:** Acrylic/plastic, subject to competition rules  
**Weapon:** Metal vertical spinner, subject to competition approval

---

## Activity 2.1: Functional Clustering

### Main Function
**Battle Robot:** Defeat and manoeuvre against opponents.

### 1. Locomotion and Drive System
- Move forward and backward.
- Turn left and right.
- Perform sharp turns.
- Push and manoeuvre against opponents.
- Maintain wheel traction.

### 2. Attack and Defence System
- Rotate the metal vertical spinner.
- Engage opponents using the weapon and front wedge.
- Push opponents using the sloped plastic wedge.
- Deflect opponent attacks.
- Protect the chassis and internal components.

### 3. Control and Power System
- Receive wireless remote-control commands.
- Control drive motor speed and direction.
- Activate and control the weapon.
- Supply electrical power to the motors and controllers.
- Provide safe power isolation and failsafe operation.

---

## Activity 2.2: Subsystem List

| Sl. No. | Subsystem |
|---:|---|
| 1 | Locomotion and Drive System |
| 2 | Attack and Defence System |
| 3 | Control and Power System |

---

## Activity 3: Interaction Details

### Subsystem 1: Locomotion and Drive System

| Interaction Type | Subsystem 2: Attack and Defence | Subsystem 3: Control and Power |
|---|---|---|
| **Spatial** | The drive system and weapon assembly share the chassis; the wheels remain clear of the weapon. | The drive motors are connected to motor drivers housed securely inside the chassis. |
| **Data** | Coordinates robot movement with weapon engagement. | Receives speed and direction commands through the motor controllers. |
| **Material** | The drive system and weapon supports attach to the chassis using competition-approved materials and fasteners. | Electrical wires connect the drive motors to their motor drivers. |

**Interaction summary:** The drive system provides mobility and pushing force while coordinating with the weapon and control systems.

### Subsystem 2: Attack and Defence System

| Interaction Type | Subsystem 1: Locomotion and Drive | Subsystem 3: Control and Power |
|---|---|---|
| **Spatial** | The front wedge and vertical spinner are positioned at the front of the chassis without obstructing the wheels. | The weapon motor and controller are mounted securely inside the robot, away from moving parts. |
| **Data** | Robot movement helps position the wedge and spinner against an opponent. | Receives weapon commands from the RC receiver and weapon controller. |
| **Material** | The wedge and weapon supports attach to the chassis using permitted materials. | Electrical wiring connects the weapon motor and controller to the power system. |

**Interaction summary:** The attack system engages opponents, while the wedge and protective structure help defend the robot.

### Subsystem 3: Control and Power System

| Interaction Type | Subsystem 1: Locomotion and Drive | Subsystem 2: Attack and Defence |
|---|---|---|
| **Spatial** | The battery, receiver and drive motor drivers are securely positioned inside the chassis. | The weapon controller and wiring are positioned away from the spinner and other moving components. |
| **Data** | Sends speed and direction commands to the drive motor controllers. | Sends weapon activation commands to the weapon controller. |
| **Material** | Electrical wires connect the battery, motor drivers and drive motors. | Electrical wires connect the battery, weapon controller and weapon motor. |

**Interaction summary:** The control and power system coordinates robot movement, weapon operation and electrical power distribution.

---

## Design Constraints and Safety

- Maximum dimensions: 1.5 ft × 1.5 ft × 1.5 ft.
- Maximum total robot weight: 3 kg.
- Target total budget: ₹20,000.
- Use acrylic and permitted plastics for the chassis, wedge and other structural parts.
- Use metal for the spinner only, as permitted by the competition rules.
- Securely mount the battery, electronics and motors.
- Provide an accessible power disconnect and configure radio-loss failsafe.
- Verify weapon guarding, spinner containment and weapon-lock requirements with the competition organisers.
- Test the robot with the weapon disabled before conducting any controlled weapon tests.

## Conclusion

The robot consists of three interconnected subsystems: locomotion and drive, attack and defence, and control and power. Their integration enables wireless movement, opponent engagement, structural protection and reliable operation within the specified competition limits.
