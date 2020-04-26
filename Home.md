Welcome to the ventilator wiki!

# Notes

## List

A list of Ambu bag ventilators is included at https://github.com/hesingh/ventilator

## Prototype vs. Production

Since MIT, Rice, and another Ambu Bag ventilator use an Arduino board, the new ventilator prototype may use Arduino.  After all, if MIT ventilator is leveraged, one has to use all their hardware and software components to replicate the design.  For production, a board can be designed to replace the Arduino and motor driver board.

## Motor
   Using a Andy Mark AM 3656 188:1 gearmotor with encoder. 
   More details at https://e-vent.mit.edu/mechanical/motor-selection/
   You cannot access the URL above unless you have registered with e-vent.mit.edu
   For India, search for motor vendors in the state of Gujarat.

## Sensor

The MIT e-vent Electricals BOM has been released few days back.  The Honeywell pressure sensor they are using is SSCDRRN100MDAA5.  See https://www.onlinecomponents.com/honeywell/sscdrrn100mdaa5-42881835.html

MIT reports this sensor part is Out of Stock everywhere.

MIT has used a digital sensor transducer which is out of stock.  So, the next step is to either find an analog sensor in large supply or develop an analog sensor from discrete semiconductor parts. The specifications of the pressure sensor are:

### Specification

Pressure sensor – Receives a voltage proportional to the pressure in the patient’s lungs. Used to determine max pressure reached during inspiration, and to trigger when the patient is attempting to breathe in during assist mode. Minimum pressure sensor selection:

Differential (to sense negative pressures)
Range of up to 100 cm H2O. This is a 2x safety factor.
Accuracy on the order of 0.5 cm H2O

### Other Details

Note pressure sensor parts work with PSI while clinicians works with cm of H20. There are 70.306957829636 cm of H20 in 1 Psi.

A picture of how the merged device (pressure sensor and pipe) looks like is included below. 

https://raw.githubusercontent.com/hesingh/ventilator/master/pres-sensor.bmp

Note, the pressure sensor is inserted in the air flow as close to the patient as possible so that correct pressure is read.  The pressure sensor, if cheap, can be thrown away after use with one Covid 19 patient, or reused with another patient.  If resused, how do we decontaminate the part?  Use a HEPA filter before the sensor?  UV, heat and humidity have been used to decontaminate face masks, but electronics is different.  Check with hospitals. 

Some sensor parts are available at this link.

http://stevenengineering.com/Tech_Support/PDFs/31PRSS.pdf


## Decontaminate Face Masks

https://www.n95decon.org/

I checked with them if their methods could be used to decon electronics.  They said they have no idea and asked to check with hospitals where the electronics is deployed.

## ICU Version

