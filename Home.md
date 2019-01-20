# Welcome to the CNC-3Dprinter wiki!

## Distinctive signs
* **5 independent stepper motor drivers**: Three of them are usually assigned to the cartesian axes X, Y, Z while the other two can be used for a 4 or 5 axes CNC, or to drive up to two extruders.
* **4 high current PWM outputs**: I have included four low-side switches for tool/extruder/general purpose driving. With a selector, you can redirect up to two digital pins to power MOSFETs. I have placed the footprint of a low-power MOS in SOT-23 (intended to drive low demanding loads like a fan) and of a high power MOS in D2Pack. The user can choose which to solder relying on the purpose.
* **6 Inputs** I have disposed 6 independent inputs with optional anti-debouncing. Three of them are connected to the internal ADC of the microcontroller.

[[https://github.com/Sixaxis9/CNC-3Dprinter/blob/master/Wiki_Img/Driver_IC.PNG|alt=Power Management]]

## Thermal Management
Thermal performance of the motor drivers are granted by the ground plane of the PCB and optional external dissipator can be applied to the plastic case of the ICs. Heat is convected to the bottom bigger plane by 12 vias placed under the IC, in correspondence with the thermal pad. Solder mask is also omitted in that zone to maximize heat transfer and allow soldering. Same foresight have been applied to the switching DC-DC converter.
Speaking of MOSFETs no particular solutions have been applied since the computed power dissipated in normal operative conditions have been considered low enough to be air dissipated.

## Power management
Power supplies for tools and motors have been kept separate. This should allow operating the motors at higher voltages in order to achieve higher efficiency. At the same time tools designed for lower voltages are widely available and much cheaper, optimizing both initial and operative costs of the build. If just one supply is to be used you should short circuit the two inputs. 5V for microcontroller and USB are obtained via a high efficiency switching DC-DC converter or an LDO (with 7805 compatible pinouts), depending on which one of the two the user intends to solder.
[[https://github.com/Sixaxis9/CNC-3Dprinter/blob/master/Wiki_Img/MOS.PNG|alt=MOS switch]]

## Stepper driving options
There are 7 configuration pins for each stepper driving IC. On the board, you can find each choice pointed out on the silkscreen. The first two points are available both on the top and the bottom of the board and can be short-circuited on 5V or GND depending on your choices. They are through hole, so you can add some pin-header to easily access them. The other three points are only on the bottom side of the board and are meant to be used less often than the one before. They have to be soldered short-circuited.
* T0-T1 stands scales the current by 100% (T0=0,T1=0), 75% (T0=1,T1=0), 50% (T0=0,T1=1), or 25% (T0=1,T1=1), affecting the torque of the motor.
* M0-M1 are used for micro stepping: full step (M0=0,M1=0), half step (M0=0,M1=1), 1/4 step (M0=1,M1=1), 1/8 step (M0=Z,M1=0), 1/16 step (M0=1,M1=Z).
* D0-D1 set the current decay in the motor windings: slow decay, fast decay, mixed decay, and AutoTune. If AutoTune is active the D0-D1 pins are ignored. 
* ATE enable AutoTune, short circuit to 5V to enable. AutoTune is a feature available in DRV8880 drivers that takes into account several factors, including non-linear currents consumption and motor ageing to find the best control current profile for driving the motor.
* TOFF sets the time off during current chopping and can be adjusted in 10, 20, or 30 µs.

## Computer interface
Within the board is included an FT232 with all necessary passive components to allow a simple connection with the computer. The USB footprint is a Type B, but four additional pins are added to extend compatibility to other type of ports using one of the several pinout boards available online.

## SD card
SD card support is included in the board. A level shifter is required since SD cards are not 5V tolerant. There is the footprint of both normal size SD and micro SD, so the user can solder the one that best fits his needs.

## LCD and encoder options
Pins for adding an LCD or an encoder are included in the board with a 4x2 connectors. Both Vcc and Gnd are provided in the pinout. Encoder inputs are connected to hardware interrupts and can be easily set in Marlin firmware Also LCD support is natively included and uses I2C communication to face pin shortage.

## Analog inputs
Analogue inputs are optimized to minimize cross-talk between the traces, and low pass filters have been added. Common values for R and C are listed in the BOM files that can be found in the code section.