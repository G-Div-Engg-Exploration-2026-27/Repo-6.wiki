
# Team 6: Battle Robot Design

A four-wheel-drive, wireless-controlled battle robot featuring a plastic front wedge and a metal vertical spinner, subject to competition approval.

## Project Specifications

| Parameter | Specification |
|---|---|
| Robot Type | Pusher-cum-Vertical-Spinner |
| Drive Mechanism | Four-Wheel Drive (4WD) |
| Control System | Wireless RC |
| Maximum Dimensions | 1.5 ft × 1.5 ft × 1.5 ft |
| Maximum Weight | 3 kg |
| Target Budget | ₹20,000 |
| Body Material | Acrylic and permitted plastics |
| Weapon Material | Metal spinner only, subject to competition rules |

---

## Activity 1: Functions from User and Designer Perspective

| No. | Functions from User Perspective | Functions from Designer Perspective |
|---:|---|---|
| 1 | Moves forward and backward smoothly. | Use a four-wheel-drive system with suitable geared motors. |
| 2 | Turns left and right. | Use differential steering with independent left-right speed control. |
| 3 | Performs sharp turns. | Use responsive motor control and suitable wheel placement. |
| 4 | Pushes opponents effectively. | Use a low-profile plastic wedge and high-grip wheels. |
| 5 | Uses a vertical spinner. | Integrate a metal spinner assembly, subject to competition approval. |
| 6 | Combines pushing and spinning. | Arrange the wedge and spinner without obstructing either function. |
| 7 | Withstands collisions. | Use a rigid, properly designed plastic chassis and protective panels. |
| 8 | Operates wirelessly. | Use a compatible RC transmitter and receiver. |
| 9 | Stops safely if control is lost. | Configure and test the receiver failsafe. |
| 10 | Protects the battery and electronics. | Secure electrical components inside a protective enclosure. |
| 11 | Runs for the required match duration. | Select a battery based on measured power consumption. |
| 12 | Meets the size limit. | Keep the complete robot within the specified dimensions. |
| 13 | Meets the weight limit. | Keep the fully assembled robot within 3 kg. |
| 14 | Maintains wheel traction. | Select suitable rubber wheels and balance the robot's weight. |
| 15 | Keeps the spinner securely mounted. | Use a properly engineered mounting and containment system. |
| 16 | Allows safe handling and shutdown. | Provide the required power disconnect and mechanical weapon lock. |
| 17 | Is easy to maintain. | Use modular construction and accessible fasteners. |
| 18 | Remains within budget. | Target a total project cost of ₹20,000. |
| 19 | Complies with competition rules. | Verify material, weapon, safety, size and weight requirements. |


# Activity 2: Function Tree

```mermaid
flowchart TD
    A["BATTLE ROBOT<br/>Defeat and manoeuvre against opponents"]

    A --> B["LOCOMOTION AND DRIVE SYSTEM"]
    A --> C["ATTACK AND DEFENCE SYSTEM"]
    A --> D["CONTROL AND POWER SYSTEM"]

    B --> B1["Move forward and backward"]
    B --> B2["Turn left and right"]
    B --> B3["Perform sharp turns"]
    B --> B4["Push and manoeuvre against opponents"]
    B --> B5["Maintain wheel traction"]

    C --> C1["Rotate the metal vertical spinner"]
    C --> C2["Engage opponents using the weapon and front wedge"]
    C --> C3["Push opponents using the sloped plastic wedge"]
    C --> C4["Deflect opponent attacks"]
    C --> C5["Protect the chassis and internal components"]

    D --> D1["Receive wireless remote-control commands"]
    D --> D2["Control drive motor speed and direction"]
    D --> D3["Activate and control the weapon"]
    D --> D4["Supply electrical power to motors and controllers"]
    D --> D5["Provide safe power isolation and failsafe operation"]

    style A fill:#d6eaff,stroke:#222,stroke-width:3px,color:#111
    style B fill:#c9edc8,stroke:#222,stroke-width:2px,color:#111
    style C fill:#c9edc8,stroke:#222,stroke-width:2px,color:#111
    style D fill:#c9edc8,stroke:#222,stroke-width:2px,color:#111

    classDef function fill:#d6eaff,stroke:#222,color:#111
    class B1,B2,B3,B4,B5,C1,C2,C3,C4,C5,D1,D2,D3,D4,D5 function
```


## Activity 3: Morphological Chart
<img width="604" height="406" alt="Screenshot 2026-10-24 114038" src="https://github.com/user-attachments/assets/376c2789-510b-4f73-8460-34389124769b" />



| No. | Subfunctions | Means 1 | Means 2 | Means 3 | Means 4 |
|---:|---|---|---|---|---|
| 1 | Drive Mechanism | 4-Wheel Drive (4WD) | 2-Wheel Drive (2WD) with Plastic Skids | Tank Tracks / Rubber Belts | Shuffler / Legged Walker |
| 2 | Primary Weapon System | Central Metal Vertical Spinner Disc | Metal Horizontal Spinner | Metal Rotating Drum | Plastic Flipper |
| 3 | Front Defence and Wedge Geometry | Sloped Plastic Wedge | Hinged Plastic Wedge | Flat UHMW-PE Bumper | Curved Acrylic Deflector |
| 4 | Chassis and Structural Frame | Modular Polycarbonate Frame | 3D-Printed PETG/Nylon Frame | Acrylic Sheet Enclosure | Thermoformed Plastic Shell |
| 5 | Power Supply System | LiPo Battery Pack | LiFePO4 Battery Pack | NiMH Battery Pack | Rechargeable Li-ion Pack |
| 6 | Weapon Power Transmission | Timing Belt Drive | Pulley and Shaft | TPU Belt Drive | Plastic Spur Gear Train |

**Note:** Means 1–4 represent alternatives. They are not intended to be combined into one robot. Metal is restricted to the spinner under the stated competition rules; verify the exact permitted materials and any exceptions with the organisers.

## Concept Design

The proposed concept consists of:

- Four driven wheels for movement and manoeuvrability.
- A low-profile plastic front wedge for pushing opponents.
- A centrally mounted metal vertical spinner, subject to approval.
- An acrylic or permitted plastic body and protective enclosure.
- A wireless RC control system.
- A rechargeable battery, motor drivers and protected wiring.
- A power disconnect, mechanical weapon lock and tested failsafe.

## Design Constraints

1. Maximum dimensions: 1.5 ft × 1.5 ft × 1.5 ft.
2. Maximum total weight: 3 kg.
3. Target budget: ₹20,000.
4. Use permitted acrylic and plastic materials for the structure.
5. Use metal for the spinner only, according to the stated rules.
6. Securely protect the battery and electronic components.
7. Comply with all weapon and operational safety requirements.

## Need Statement

Design and develop a compact, durable, wireless-controlled, four-wheel-drive battle robot with a plastic front wedge and a metal vertical spinner, subject to competition approval. The robot should manoeuvre effectively, push opponents, withstand collisions and protect its internal components. It must remain within the maximum dimensions of 1.5 ft × 1.5 ft × 1.5 ft, the 3 kg weight limit and the target budget of ₹20,000.

## Future Improvements

- Improve manoeuvrability and wheel traction.
- Reduce unnecessary structural weight.
- Improve component accessibility and repairability.
- Test wireless reliability and failsafe operation.
- Verify spinner containment and safety before competition.