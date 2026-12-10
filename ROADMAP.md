# Prototype roadmap

Start with the syrup-only dispenser. Use the [parts list](bom/BOM.md) and [system architecture](docs/ARCHITECTURE.md) for the component and layout requirements.

## 1. Select the parts

- [ ] Select the bottles, vented caps, dip tubes, inlet connectors, and nozzle check valves.
- [ ] Check that the pumps can supply the target flow with chilled syrup. Record their operating current, starting current, and permitted operating time.
- [ ] Confirm food-contact suitability for the syrup, essential oils, and cleaning products.
- [ ] Measure the bottles with their caps and tubes in place. Select a refrigerator and a tube route.
- [ ] Add suppliers, part numbers, prices with VAT, and shipping to the parts list. Compare the dispenser subtotal with €150. List the refrigerator separately.
- [ ] Record compatible bag-in-box connectors. For the carbonator upgrade, record the parts, cylinder cost, and installation checks.

## 2. Wire the prototype

- [ ] Select the controller, pump drivers, and power adapter. Use the pump operating and starting currents to select the adapter.
- [ ] Draw the circuit and wiring diagrams. Include connector pins, wire sizes, fuse ratings, and protection from motor voltage spikes.
- [ ] Keep wiring clear of leaks. Install supports where the wires pass through the enclosure.
- [ ] Measure the supply voltage when a pump starts. Check driver temperature after repeated doses.
- [ ] Check that the pumps stay off at power-on and after a reset or power interruption.
- [ ] Record the valve connection, status signals, and added loads for the carbonator.

## 3. Program and calibrate the dispenser

- [ ] Add the button controls for dispensing, filling an empty syrup line, and starting calibration.
- [ ] Check the stop command and maximum operating time. Push the two buttons at the same time and check that only one pump operates.
- [ ] Measure the doses from each line with full bottles and with a low syrup level. Do these checks at different syrup temperatures.
- [ ] Set a permitted dose range. Record the target volume, measured volumes, and pump operating time for each flavor.
- [ ] Check for drips and flavor transfer. Check that you can remove the wetted parts for cleaning.
- [ ] Make a 250 mL drink with 42 mL of syrup and 208 mL of water. Record the volumes for recipes that use a different ratio.

## 4. Model the enclosure in OpenSCAD

- [ ] Model the enclosure and the mounts for the pumps, nozzle tips, buttons, and electronics.
- [ ] Use adjustable dimensions for the pump mounts, tube clearance, cup space, and fasteners.
- [ ] Check the 300 mm width, 350 mm depth, and 400 mm height targets. Keep tubes and wires clear of moving parts and hot surfaces.
- [ ] Check access to the tubes, valves, drip tray, and electronics cover. Keep printed parts out of the liquid paths.
- [ ] Add the OpenSCAD source and record the fit measurements from the prototype.
