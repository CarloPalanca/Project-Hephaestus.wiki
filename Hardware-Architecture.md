---

# ⚡ **Hardware Architecture**
This section details the physical and electronic design of the Smart Sumo Robot.

---

## 🧱 Components
* Arduino IDE
* Arduino Uno Microcontroller
* Adafruit 2.0 L293D Motor Driver
* TCRT5000 3-Channel Line Sensor
* 1 Ultrasonic Distance Sensor
* 1 Ultrasonic Distance Sensor Bracket
* 2 3.7V 18650 Li-ion Batteries
* 2-Cell Battery Holder
* 2 N20 300RPM or 6V Geared DC Motor with Wheels
* 2 N20 Motor Bracket
* Caster Wheel
* Laser Cut Acrylic / Metal Sheet
* 3M Nuts, Bolts, Spacers
* 2 SG90 Servo Motors (Optional)

---

## 🔋 System Diagram
```
BAT 2S → Switch → Fuse ──+─> L293D MOTOR VIN ──> DC Motors
                        |
                        +─> 5V BUCK ──> Arduino UNO (5V)
                                      ├─> TCRT5000 (5V)
                                      ├─> Ultrasonic sensor (5V)
                                      └─> SG90 servos (5V)  (if used; or use separate servo power)
Signal: Arduino PWM/DIR -> L293D inputs; Servo control pins -> Arduino PWM outputs
GND common
```

---

## ⚙️ Power Flow
* Servos note: If SG90 servos are used, power them from the 5V buck with adequate current (each ~500–700 mA on stall). For more than one servo or heavy load, use a separate 5V regulator for servos to avoid digital resets.
* Ultrasonic sensor runs at 5V — connect to same 5V rail as Arduino.
* Motors: Battery → L293D → motors; add decoupling caps.

---

## ⚠️ Notes
- Always power off the robot before rewiring.  
- Use a dedicated switch for safe operation.  
- Keep sensor cables short to reduce noise interference.