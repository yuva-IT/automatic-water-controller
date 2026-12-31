# automatic-water-controller
yuvaraj's hackathon project


ABSTRACT

Overhead water tanks that are filled by electric pumps are common in homes, schools,
farms and small buildings. When the pump is switched on and off by hand, the tank is
frequently allowed to overflow, wasting water and electricity, and the pump may continue
to run when the source tank has run dry, which damages it. This project presents an
Automatic Water Level Controller that removes the need for manual switching. The
system uses an Arduino UNO, two analog water-level sensors, a 5V relay module and a 6V
DC mini water pump.

One sensor is placed in the overhead tank and is connected to analog input A0. The second
sensor is placed in the sump (source) tank and is connected to analog input A1. The
Arduino reads both sensors every 500 milliseconds and compares each reading with a
calibrated threshold of 300. The relay, connected to digital pin D7, is energised only when
the sump contains water and the overhead tank is not full. In every other situation the relay
is released and the pump stops. The decision therefore protects the pump against dry
running and the tank against overflow at the same time. The readings and the pump status
are displayed on the Arduino Serial Monitor at 9600 baud, which is also used to calibrate
the threshold.

The prototype was built on a tabletop with two plastic tanks, a silicone water tube and a
separate regulated supply for the pump. It demonstrates that low-cost sensors and a
general-purpose microcontroller can automate a routine household task reliably. The report
describes the hardware, the circuit, the control algorithm, the calibration procedure, the
observed behaviour and the limitations of the prototype, and it outlines future
improvements such as an LCD display, buzzer alerts, remote monitoring through SMS or a
mobile application, a solid-state relay for larger pumps, and solar power for off-grid use.

Keywords: Arduino UNO, water-level sensor, relay module, DC pump, automation, water
conservation.

                                 TABLE OF CONTENTS

CHAPTER / TITLE                                             PAGE

ACKNOWLEDGEMENT                                             iii

ABSTRACT                                                    iv

LIST OF FIGURES                                             vi

LIST OF TABLES                                              vii

LIST OF ABBREVIATIONS                                       viii

1. INTRODUCTION                                             1

1.1 Background                                              1

1.2 Problem Statement                                       1

1.3 Objectives                                              2

1.4 Scope and Applications                                  2

1.5 Organization of the Report                              3

2. REVIEW OF LITERATURE                                     3

2.1 Water-Level Sensing Techniques                          3

2.2 Published Arduino-Based Controllers                     4

2.3 Pump Switching and Control Strategy                     4

3. SYSTEM DESIGN AND IMPLEMENTATION                         6

3.1 Block Diagram                                           6

3.2 Components Required                                     6

3.3 Working Principle                                       7

3.4 Circuit and Assembly                                    7

3.5 Program and Calibration                                 8

4. RESULTS AND DISCUSSION                                   10

4.1 Testing Procedure                                       10

4.2 Observations                                            11

5. CONCLUSION AND FUTURE SCOPE                              12

REFERENCES                                                  13

                              LIST OF FIGURES

FIGURE NO.   FIGURE NAME                                                      PAGE NO.

1.1          Layout of the proposed system: sump, pump, overhead tank,        1
             sensors and controller

2.1          Single-threshold switching and switching with hysteresis         5

3.1          Block diagram of the Automatic Water Level Controller            6

3.2          Circuit connection diagram of the system                         8

3.3          Flowchart of the control algorithm                               9

4.1          Prototype testing and Serial Monitor output                      11

4.2          Levels and pump status during one filling cycle (illustrative)   11

                             LIST OF TABLES

TABLE NO.   TABLE NAME                                               PAGE NO.

2.1         Comparison of water-level sensing techniques             3

2.2         Comparison of related works with the present project     4

3.1         List of components used                                  6

3.2         Truth table of the pump control logic                    7

3.3         Pin assignment of the system                             7

4.1         Test cases and observed pump behaviour                   11

4.2         Comparison between manual operation and the controller   12

                 LIST OF ABBREVIATIONS

ADC       Analog-to-Digital Converter
COM       Common terminal (relay)
DC        Direct Current
GND       Ground
GSM       Global System for Mobile Communications
IDE       Integrated Development Environment
IoT       Internet of Things
LCD       Liquid Crystal Display
NC / NO   Normally Closed / Normally Open contact
SDG       Sustainable Development Goals
SMS       Short Message Service
SSR       Solid-State Relay
UART      Universal Asynchronous Receiver-Transmitter
USB       Universal Serial Bus
VCC       Positive supply voltage

1. INTRODUCTION
1.1 Background
Water is a limited resource, and its careful use is a global concern; clean water and
responsible consumption form part of the United Nations Sustainable Development Goals 6
and 12 [12]. In many homes, schools, farms and small buildings, water is stored in a sump
and lifted to an overhead tank by an electric pump, from where it flows by gravity to the
taps. This arrangement works well only if the pump is switched on and off at the right time.

In practice the pump is switched by hand. A person turns it on and often forgets to turn it
off, so the overhead tank overflows and both water and electricity are wasted. If the sump is
empty, a pump that is switched on runs dry, overheats and wears out quickly. Checking
both tanks before every operation is inconvenient, especially when the tanks are difficult to
reach. This project removes the need for manual switching by using an Arduino UNO, two
analog water-level sensors, a 5V relay module and a 6V DC mini water pump.

The sump and the overhead tank in a typical building are often far apart and out of sight,
which makes it hard for a person to know when to start or stop the pump. Water-level
sensors and a small controller can do this job continuously. The same idea is used in
industrial tank-level controllers, but the cost and complexity of those systems put them out
of reach for many homes and small institutions, which is why a simple Arduino-based
version is attractive.

                                                                                  Overhead tank                 Top sensor
                                                                                                                (to A0)

                                       Water tube

          Bottom sensor (to A1)

                    Sump tank

                                                           Arduino                Relay          Power6V
                                                                                                       supply
                       Pump
                                                            UNO                   module

                                  Water flows from the sump to the overhead tank when the pump is ON

    Figure 1.1 Layout of the proposed system: sump, pump, overhead tank, sensors and controller

1.2 Problem Statement
Manual operation of a water pump has three recurring problems: (i) overflow of the
overhead tank, (ii) continued running of the pump when the sump has insufficient water,
and (iii) the time and attention needed to check both tanks. A low-cost solution is needed
that senses both water levels, decides automatically and acts without a person being present.

Proposed solution. The top-tank sensor is connected to analog pin A0 and the sump sensor
to A1. The Arduino compares each reading with a calibrated threshold and drives a 5V

relay on digital pin D7, which switches a separate supply for the 6V DC mini pump. The
rule is simple: pump ON if the sump has water and the overhead tank is not full; otherwise
pump OFF. The readings and the pump status are printed on the Serial Monitor every 500
ms.

1.3 Objectives
 •   To monitor the sump tank and the overhead tank using two analog water-level sensors.
 •   To turn the pump ON only when the sump contains water and the overhead tank is not
     full.
 •   To turn the pump OFF when the overhead tank is full or the sump has insufficient
     water, preventing overflow and dry running.
 •   To display the sensor readings and pump status on the Arduino Serial Monitor for
     testing and calibration.
 •   To keep the design simple, inexpensive and easy to reproduce.

1.4 Scope and Applications
The project is a tabletop prototype that demonstrates the control principle with a mini DC
pump. It is intended for learning, demonstration and small-scale use, and it is not designed
for mains-powered household pumps or high-voltage systems. Applying the idea to a mains
pump would need a correctly rated contactor or solid-state relay, proper insulation and
protection, and sensors suitable for long immersion, and should be done only by qualified
persons.

Direct benefits

 •   Water saving: the pump stops as soon as the overhead tank is full, so no water is lost
     to overflow.
 •   Energy saving: the pump runs only while water actually needs to be transferred.
 •   Fully automatic: no manual switching is needed during normal operation.
 •   Dry-run protection: the pump is not started when the sump has insufficient water,
     which reduces wear.
 •   Low cost and easy testing: inexpensive parts and a Serial Monitor display of the
     readings.
Indirect benefits

 •   Convenience and time saving for household members; longer pump life and lower
     maintenance cost.
 •   Reduced stress on the water supply and a small environmental benefit, in line with
     SDG 6 and SDG 12.
 •   Educational value, and scalability to schools, farms, hostels and apartments with
     suitable hardware.

Applications: homes and apartments, schools and hostels, small farms and gardens, small
commercial buildings and educational demonstrations of sensors, relays and embedded
programming.

1.5 Organization of the Report
 •   Chapter 1 gives the background, problem statement, objectives, scope and
     applications.
 •   Chapter 2 reviews water-level sensing techniques, published Arduino-based
     controllers and control strategies.
 •   Chapter 3 describes the block diagram, components, working principle, circuit,
     assembly, program and calibration.
 •   Chapter 4 presents the testing procedure, observations, comparison with manual
     operation and limitations.
 •   Chapter 5 gives the conclusion and future scope, followed by the references.

2. REVIEW OF LITERATURE
2.1 Water-Level Sensing Techniques
Several methods can detect the level of water in a tank. Float switches are robust but give
only one fixed level and have moving parts. Conductive probes detect water because it
completes a circuit between electrodes; they are very cheap but corrode. Analog
water-level sensor modules have exposed parallel copper traces whose resistance falls as
more of the board is covered, so the output voltage rises with depth and can be read by the
ADC of a microcontroller. Ultrasonic sensors measure the distance to the water surface
without touching the water and are used in most published Arduino works [1]–[5].
Capacitive and pressure sensors are accurate and durable but costlier and need signal
conditioning.
                         Table 2.1 Comparison of water-level sensing techniques
 Method                       Contact      Output              Cost           Main drawback
 Float switch                 Yes          Digital             Low            Single fixed level
 Conductive probe             Yes          Digital / analog    Very low       Corrosion
 Analog level sensor          Yes          Analog 0–5 V        Very low       Corrosion, calibration
 Ultrasonic (HC-SR04)         No           Pulse width         Low            Needs clear air path
                                                               Medium–hi
 Capacitive / pressure        Yes / No     Analog / digital                   Cost, conditioning
                                                               gh

The analog sensor was chosen for this project because it is inexpensive, needs only one
analog pin, and its value can be viewed in the Serial Monitor, which makes calibration
transparent for students. Arduino is an open-source platform designed to make it easy to
read sensors and drive actuators [7], [8]; the Arduino UNO uses the ATmega328P [9],
whose 10-bit ADC converts 0–5 V into values 0–1023 [10]. Because an Arduino pin

supplies only about 20 mA [9], a relay module is used to switch the pump and to isolate the
controller from the motor.

2.2 Published Arduino-Based Controllers
Nancy Rachel et al. [1] and Pooja K. et al. [2] describe Arduino-based water level
indicators and controllers in which an ultrasonic sensor at the top of the tank measures the
distance to the water, and a relay starts the pump when the level is low and stops it when the
level is high, with a display of the level. A prototype reported in IOP Conference Series [3]
uses an ultrasonic sensor and a servo to operate a water gate, classifies the level into three
conditions and adds LCD and sound output. The Buletin Fisika study [4] combines an
ultrasonic sensor, SIM800L SMS module, LCD and relay, and notes that the sensor must be
calibrated before testing. Shilpa et al. [5] present a similar controller with a relay and an
optional solenoid valve, stressing low cost and easy installation. The NIJOTECH work [6]
proposes a non-intrusive controller for domestic overhead and underground tanks, which is
the same two-tank situation as in this report.
                  Table 2.2 Comparison of related works with the present project
 Ref.         Sensing               Outputs / extras                      Tanks
 [1]          Ultrasonic            Relay, motor, display                 Overhead
 [2]          Ultrasonic            Relay, 7-segment display              Single
 [3]          Ultrasonic            Servo gate, LCD, sound                Single
 [4]          Ultrasonic            Relay, LCD, SMS                       Single
 [5]          Ultrasonic            Relay, solenoid valve option          Overhead
                                                                          Overhead +
 [6]          Wave reflection       Automatic pump control
                                                                          underground
                                    Relay, Serial Monitor, dry-run
 This work    Analog sensors                                              Sump + overhead
                                    protection

Research gap. Most published works monitor a single tank and concentrate on measuring
the level. A pump driven only by the overhead level can still run dry when the sump is
empty. This project places one low-cost sensor in each tank and applies a two-condition
rule, so the pump is protected from dry running and the tank from overflow with the same
hardware. The contribution is a compact, understandable and reproducible implementation
of two-tank control rather than a new sensing technique.

2.3 Pump Switching and Control Strategy
A motor is an inductive load: it draws a larger current when starting and produces a voltage
spike when switched off, so it is switched through a relay with its own supply rather than
from a microcontroller pin. The simplest control strategy is ON/OFF control, where the
pump is on below a set-point and off above it. With a single set-point, ripples can make the
controller switch rapidly (chattering); the usual remedy is hysteresis, with a lower level to
switch on and a higher level to switch off (Figure 2.1). The prototype uses a single
threshold for clarity, and hysteresis is proposed as a future improvement.

                                 Single threshold (current design)
       ON

                                                                     ON / OFF thresholds
Pump                                                                 separated (hysteresis)

       OFF

                                  Water level in overhead tank

         Figure 2.1 Single-threshold switching and switching with hysteresis

3. SYSTEM DESIGN AND IMPLEMENTATION
3.1 Block Diagram
The controller is a closed-loop system: the sensors observe the two tanks, the Arduino
decides, the relay acts on the pump, and the result (a rising overhead level and a falling
sump level) is observed again by the sensors. Figure 3.1 shows the signal flow. The
Arduino, sensors and relay module are powered from the USB 5V supply, while the pump
has its own regulated 6V supply, because a motor draws more current than the Arduino 5V
pin can supply and adds electrical noise.

                                                                           DC mini water
                                                                            pump (6V)
      Overhead tank
                               A0
     water-level sensor
                                            Arduino UNO          D7       5V relay module
                                           (ATmega328P)                   (IN, VCC, GND,
                                          A0, A1, D7, Serial                 COM, NO)

        Sump tank              A1
     water-level sensor                            USB

                                            PC / Serial                     Pump power
                                           Monitor (9600)                   supply (6V)

                  Figure 3.1 Block diagram of the Automatic Water Level Controller

3.2 Components Required
                                    Table 3.1 List of components used
 S.No
         Component                                       Qty   Function
 .
         Arduino UNO (ATmega328P, 5 V, 16                      Reads sensors, makes the decision,
 1                                                       1
         MHz, 10-bit ADC)                                      drives the relay
         Analog water-level sensor module (VCC,                Detects water in overhead tank and
 2                                                       2
         GND, S)                                               sump
         5V single-channel relay module
 3                                                       1     Switches the pump supply
         (active-LOW; COM, NO, NC)
                                                               Moves water from sump to overhead
 4       6V DC mini submersible water pump               1
                                                               tank
 5       Regulated 6V power supply for the pump          1     Powers the pump separately
 6       Breadboard, jumper wires, USB cable             –     Connections, power and programming
         Two plastic tanks and a silicone water
 7                                                       2+1   Sump, overhead tank and water path
         tube
 8       PC with Arduino IDE and Serial Monitor          1     Programming, testing and calibration

The Arduino UNO reads the overhead sensor on A0 and the sump sensor on A1 and
controls the relay from D7. Each sensor module acts as a variable resistor in a voltage

divider: the more of its traces are under water, the higher the voltage on its signal pin. The
relay module isolates the pump circuit; it is active-LOW, so a LOW signal on IN connects
COM to NO and starts the pump, and a HIGH signal opens the circuit. The pump must
never run dry, because the surrounding water cools and lubricates it, which is why the sump
is monitored.

3.3 Working Principle
The sensors give analog values from 0 to 1023. The sump reading is compared with a
threshold of 300 to decide whether the sump has water, and the overhead reading is
compared with the same threshold to decide whether the tank is full. The pump is ON only
when sump has water AND tank is not full (Table 3.2). All other states keep the pump OFF,
which is a fail-safe design; the relay is also set HIGH (pump OFF) at start-up so the pump
does not run when the board is powered or reset.
                          Table 3.2 Truth table of the pump control logic
 State      Sump has water    Overhead tank full     Relay input (D7)       Pump
 1          Yes               No                     LOW                    ON
                                                                            OFF (overflow
 2          Yes               Yes                    HIGH
                                                                            prevented)
 3          No                No                     HIGH                   OFF (dry run prevented)
 4          No                Yes                    HIGH                   OFF

3.4 Circuit and Assembly
The pump supply positive goes to the relay COM terminal, the NO terminal goes to the
pump positive wire, and the pump negative returns directly to the supply negative. The
relay VCC, GND and IN pins connect to Arduino 5V, GND and D7; the sensor VCC and
GND pins connect to the 5V and GND rails and the signal pins to A0 and A1 (Table 3.3).
The sump is placed lower and the overhead tank higher, the pump sits in the sump and a
silicone tube leads to the overhead tank, and each sensor is fixed vertically with its tip at the
level to be detected. The wiring is checked twice before power is applied.
                              Table 3.3 Pin assignment of the system
 Arduino pin        Connected to                                  Purpose
 A0                 Signal (S) of overhead-tank sensor            Top-tank level
 A1                 Signal (S) of sump sensor                     Bottom-tank level
                                                                  Relay control (LOW = pump
 D7                 IN of relay module
                                                                  ON)
 5V / GND           VCC / GND of both sensors and relay           Power and common ground
 Relay COM, NO      In series with pump and 6V supply             Switches the pump circuit

                                                         +5V

                                                               5V                        5V RELAY MODULE
                                                ARDUINO UNO
                              +5V
                                                                          +5V       VCC
        Top-tank          S
                                                 A0
         sensor                                                          GND        GND
                              GND

                                                                    D7              IN
                                                                         D7 to IN
                              +5V                                                     COM        NO          NC
         Sump             S
                                                 A1
         sensor
                              GND

                                                                                         +            +
                                                               GND

                                                                                    6 V supply            DC pump
                                                        GND

        All +5V points are joined together; all GND points are joined together.
                                                                                    pump circuit has its own supply

                              Figure 3.2 Circuit connection diagram of the system

3.5 Program and Calibration
The sketch was written in the Arduino IDE [11]. After setting D7 as an output with the
relay OFF (HIGH) and opening the serial port at 9600 baud, loop() reads both sensors,
prints them, evaluates the two conditions, drives the relay, prints the pump status and waits
500 ms (Figure 3.3). The conditions are bottomHasWater = bottom > 300 and
topIsFull = top >= 300; both comparisons keep the pump off in case of doubt.
The complete program (blank lines omitted) is given below.

                                  START

                        Define pins; threshold = 300

                    Set D7 as OUTPUT; relay OFF (HIGH)

                          Start Serial at 9600 baud

                       Read A0 (top) and A1 (bottom)

                            Print both readings

Relay HIGH   NO           Sump reading > 300 AND         YES   Relay LOW
Pump OFF                    top reading < 300 ?                 Pump ON

                             Print pump status;
                                wait 500 ms

                                                                       repeat

             Figure 3.3 Flowchart of the control algorithm

 // Pin Definitions
 const int topSensorPin = A0;
 const int bottomSensorPin = A1;
 const int relayPin = 7;
 // Water detection threshold
 const int waterThreshold = 300;
 void setup() {
   pinMode(relayPin, OUTPUT);
   // Pump OFF at startup
   digitalWrite(relayPin, HIGH);
   // Serial communication
   Serial.begin(9600);
 }
 void loop() {
   // Read both water sensors
   int topWaterLevel = analogRead(topSensorPin);
   int bottomWaterLevel = analogRead(bottomSensorPin);
   // Display sensor readings
   Serial.print("Top Tank: ");
   Serial.print(topWaterLevel);
   Serial.print(" | Bottom Tank: ");
   Serial.println(bottomWaterLevel);
   // Check water availability
   bool bottomHasWater =
       bottomWaterLevel > waterThreshold;
   // Check whether top tank is full
   bool topIsFull =
       topWaterLevel >= waterThreshold;
   // Automatic pump control
   if (bottomHasWater && !topIsFull) {
     digitalWrite(relayPin, LOW);
     Serial.println("PUMP: ON");
   }
   else {
     digitalWrite(relayPin, HIGH);
     Serial.println("PUMP: OFF");
   }
   delay(500);
 }

Calibration. The initial threshold of 300 (about 1.47 V, since one ADC step is 5 V / 1023 ≈
4.89 mV) is only a starting value. With the pump supply disconnected, the dry and wet
readings of each sensor are noted from the Serial Monitor, the threshold is set clearly
between them, the sketch is uploaded again and the test is repeated before a full cycle is
run.

4. RESULTS AND DISCUSSION
4.1 Testing Procedure
One plastic container served as the sump and a higher one as the overhead tank, with a 6V
pump in the sump and a silicone tube to the overhead tank. One sensor was fixed in each
container and connected to A0 and A1, the relay to D7, and the Serial Monitor was set to
9600 baud. The sensors were first checked individually (low reading when dry, higher
when dipped in water), the threshold was confirmed, and then each of the four tank
conditions of Table 3.2 was created and the relay indicator, pump and Serial Monitor were
observed. Finally, complete filling cycles were run with water in the sump. Each loop prints
one line such as “Top Tank: <value> | Bottom Tank: <value>” followed by “PUMP: ON”
or “PUMP: OFF”.

                                     [ Insert photograph here ]
                        Prototype set-up, Serial Monitor and relay/pump in ON state

                        Figure 4.1 Prototype testing and Serial Monitor output

4.2 Observations
The prototype behaved as designed. With the sump sensor wet and the overhead sensor dry,
the Serial Monitor printed “PUMP: ON”, the relay indicator glowed and the pump lifted
water to the overhead tank. When the overhead sensor became wet above the threshold the
pump stopped even though the sump still had water, so overflow is prevented. With the
sump dry the pump stayed off, so dry running is prevented. The pump was also OFF after a
power reset.
                          Table 4.1 Test cases and observed pump behaviour
 Test    Sump sensor                        Overhead sensor               Expected pump              Observed pump
 1       Wet                                Dry                           ON                         ON
 2       Wet                                Wet                           OFF                        OFF
 3       Dry                                Dry                           OFF                        OFF
 4       Dry                                Wet                           OFF                        OFF
         Water removed during
 5                                          Dry                           ON then OFF                ON then OFF
         pumping
 6       Reset with tank full               Wet                           OFF at start-up            OFF at start-up
                  OFF                       Pump ON                                OFF (tank full)

                                                                                    Overhead tank level

        Level

                                                                                    Sump level

                                        Time (one filling cycle, illustrative)

                Figure 4.2 Levels and pump status during one filling cycle (illustrative)

                  Table 4.2 Comparison between manual operation and the controller
 Aspect                 Manual operation                      Automatic controller
                                                              Automatic: sump has water and tank
 Switching on           Person must check both tanks
                                                              not full
 Switching off          Person must return in time            Automatic when overhead tank is full
 Overflow / dry
                        Possible if forgotten or sump empty   Prevented by the two sensors
 running
 Supervision            Continuous attention                  None in normal operation

The program is re-evaluated every pass of the loop (about 0.55 s, including serial printing at
9600 baud), so the pump reacts within about half a second of a change in a sensor.
Compared with manual operation, the controller needs no supervision and prevents both
overflow and dry running; compared with the ultrasonic controllers [1]–[5] it gives only a
wet/dry decision per tank, but it is cheaper and easier to calibrate.

Limitations. (i) The exposed copper traces corrode under continuous voltage, so readings
drift; (ii) the threshold depends on the water and sensor and needs recalibration; (iii) one
threshold is used for switching on and off, so ripples near the threshold can cause
chattering; (iv) each tank gives only wet/dry information; (v) the design is for low-voltage
tabletop use only; and (vi) a sump sensor that always reads high would let the pump run
dry, so a maximum run-time limit is advisable.

5. CONCLUSION AND FUTURE SCOPE
An Automatic Water Level Controller was designed, built and tested using an Arduino
UNO, two analog water-level sensors, a 5V relay module and a 6V DC mini pump. The
pump runs only when the sump has water and the overhead tank is not full, so manual
switching is removed, overflow is prevented and the pump is protected from dry running.
The Serial Monitor made testing and calibration easy, and the relay with a separate pump
supply kept the controller isolated from the load. The work also gave practical experience
in sensor interfacing, analog-to-digital conversion, relay control and embedded
programming.

Future scope:

 •   LCD display of tank and pump status, and buzzer/LED alerts for low sump level and
     full tank.
 •   Separate thresholds with hysteresis, averaging of readings and a maximum run-time
     limit to avoid chattering and sensor failure.
 •   Multi-stage or continuous sensing (ultrasonic or pressure) and non-contact or
     corrosion-resistant sensors.
 •   SMS (GSM) or Wi-Fi (ESP8266/ESP32) alerts, a mobile application and data logging
     for remote monitoring.
 •   Solid-state relay or contactor for larger AC pumps, and solar power for off-grid use.

REFERENCES
[1]   P. Nancy Rachel, D. Sophia, G. Sandhya Rani, J. Jahnavia Rishika and P. Sai Annapurna,
      “Automatic Water Level Indicator and Controller by using Arduino,” International Research
      Journal of Engineering and Technology (IRJET), vol. 6, no. 4, 2019.
[2]   Pooja K., Kusumavathi, Pavithra, Nishmitha and A. D. Shetty, “Automatic Water Level Indicator
      and Controller using Arduino,” International Research Journal of Engineering and Technology
      (IRJET), vol. 7, no. 5, May 2020.
[3]   “Prototype of Water Level Control System,” IOP Conference Series: Materials Science and
      Engineering, vol. 384, art. 012032, 2018, doi: 10.1088/1757-899X/384/1/012032.
[4]   “Controlled water level using an ultrasonic sensor and Short Message Service (SMS) based,”
      Buletin Fisika, vol. 23, no. 2, pp. 121–129, Sep. 2021.
[5]   A. Shilpa, S. Sai Anand Reddy, B. Pranathi et al., “Automatic Water Level Controller,” Journal of
      Engineering Sciences, vol. 14, no. 6, 2023.
[6]   “Automated non-intrusive control system for monitoring the water level of domestic overhead and
      underground reservoir tanks,” Nigerian Journal of Technology (NIJOTECH), 2018.
[7]   M. Banzi and M. Shiloh, Getting Started with Arduino, 3rd ed. Sebastopol, CA, USA: Maker
      Media, 2014.
[8]   S. Monk, Programming Arduino: Getting Started with Sketches, 2nd ed. New York, NY, USA:
      McGraw-Hill Education, 2016.
[9]   Microchip Technology, ATmega328P 8-bit AVR Microcontroller Datasheet.
[10] Arduino Documentation, “analogRead(),” https://docs.arduino.cc/language-reference/
[11] Arduino Documentation, https://docs.arduino.cc/
[12] United Nations, “Sustainable Development Goal 6: Ensure availability and sustainable
      management of water and sanitation for all,” https://sdgs.un.org/goals/goal6
[13] Datasheets and product specifications of the water-level sensors, 5V relay module and 6V DC
      pump used in the prototype.
