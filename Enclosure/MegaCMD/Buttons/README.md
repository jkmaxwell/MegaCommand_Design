# MegaCMD button caps

Replacement caps for the **MegaCMD (PCB marked SMD 1.0, 08/21)** controller used with the Elektron Machinedrum. These fit the switches on the MegaCMD. Check your switch and panel dimensions before printing for other revisions.

## Why I changed them

On my build, the original caps sat about 4.1 mm above the faceplate and rocked when pressed off-center. I wanted 3.4 mm of exposed height, a steadier press and a rounded edge without tapering the sides. My faceplate measures 10.5 mm from its top surface to the PCB.

The center peg seats in the switch cup. The short, thin leg clears the cup and stops against the switch housing. The longer leg extends toward the PCB. I widened it inward to reduce side play without changing the outside of the cap. At one switch a solder joint sits directly under that leg, so there's a second version with clearance for it.

## Which file to print

| File | Contents |
| --- | --- |
| [Standard](MegaCommand-standard.stl) | One cap with a full long leg |
| [Notched](MegaCommand-notched.stl) | One cap with a 3.4 mm deep × 1.7 mm high cutout in the long leg |
| [Black batch](MegaCommand-Black-4.stl) | Four standard caps |
| [White batch](MegaCommand-White-4.stl) | Two standard and two notched caps |

For one controller I use two black standard caps, one white standard cap and one white notched cap. The two batch files make **two sets**. Color is a filament choice. Pick the leg shape based on the PCB.

## Fit check

Print one at 100% scale in millimeters. Each model measures 15 × 6 × 13.2 mm overall. Hold the cap face up with the legs pointing down and the long leg on your left. The notch opens toward you at the bottom of that leg. Align it with the solder joint.

Check that the peg seats fully, the switch clicks when pressed near either end and the cap returns freely. If a leg hits before the click, check the switch housing, solder clearance and faceplate spacing before printing a batch.

## Printing

The STLs are already face down. I printed the two colors separately on a Bambu Lab H2D with a 0.4 mm nozzle, PLA Basic, 0.12 mm Fine layers, a 0.20 mm first layer and three walls. No supports, raft or brim.

The face takes the texture of the plate. A DarkMoon Satin plate gave a finer finish than textured PEI. For the H2D size I used Smooth PEI / High Temp at 55 °C in Bambu Studio. Printing on the legs proved unreliable on these small parts.

## Credit

Based on the original two-leg `Button 2LG 3.53 6.47.stl` shared on Discord for [JMamma's MegaCMD](https://github.com/jmamma/MegaCMD). Thanks to JMamma and the MegaCMD community. These are my fit and finish revisions for the board above.
