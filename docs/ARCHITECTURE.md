# System architecture

## 1. Prototype design targets

The countertop unit houses the pumps and controls. The refrigerator sits beside or below it. Select the bottle and tube route before you fix the unit dimensions.

| Item | Design target |
| --- | --- |
| Standard serving | 250 mL total, with 42 mL syrup and 208 mL cold sparkling water |
| Countertop unit | Up to 300 mm wide × 350 mm deep × 400 mm high. The refrigerator needs its own space. |
| Chilled storage | Tabletop refrigerator or insulated compartment that can keep the syrup at its required storage temperature |
| Fluid connections | Tubing measured in millimeters. Use British Standard Pipe Parallel (BSPP, marked G) for threaded ports where needed. |
| Electrical | An external 12 V direct-current (DC) supply. If 24 V is necessary for the selected components, use a 24 V supply. Use an ESP32 or Arduino Nano controller. |
| Sourcing and cost | Use Germany and EU suppliers as the reference market. See the [parts list](../bom/BOM.md) for cost targets. |

Measure the bottles with their caps in place. Leave space to remove a bottle without bending its tube sharply. Check that the cup and drip tray fit below the outlets.

Use an existing opening in the refrigerator or pass the tubes at the door seal. Do not deform the seal or pinch the tubes. Do not damage the refrigerator cabinet, wiring, or refrigerant lines.

## 2. Syrup paths and containers

Each flavor has its own container, pump, and nozzle. A peristaltic pump squeezes a tube to move syrup. The syrup touches the tube and stays clear of the pump mechanism.

Identify the two ends of each syrup line. Use short inlet tubes. Prevent sharp bends in the tubes. Keep the vertical distance from the syrup to the pump small. Keep the nozzle tips above the liquid level in a full cup. Install the tubes in positions where leaks cannot reach the electronics.

| Container | How it connects and operates |
| --- | --- |
| Vented bottle | Use an upright glass or food-grade polyethylene terephthalate (PET) bottle. Fit a cap with a protected, cleanable air vent and a dip tube that draws syrup from near the bottom. Keep clearance between the tube end and the bottom of the bottle. The vent lets air replace the syrup as the pump removes it. This keeps the bottle at the same pressure as the surrounding air. |
| Bag-in-box (BiB) | Fit the quick-disconnect connector that matches the valve on the flexible pouch. Connect it to the pump inlet with an adapter. The pouch collapses as the pump removes syrup. Air does not go into the pouch. Check that the connector and adapter let cold syrup flow at the required rate. |
| Small closed container | Use a collapsible liner or fit a lid with a protected air vent and dip tube. A rigid container needs replacement air to keep syrup flowing as the liquid level falls. |

### 2.1 Tubing, connectors, and nozzle valves

- Install the same type of removable connector at the two pump inlets. Each container assembly needs the mating connector. Record the inner diameter and outer diameter of the tube. Record the seal type and the clearance for each connector.
- Use tubing approved by the pump maker for the section that the pump squeezes. Platinum-cured silicone is a candidate for this section if it is compatible with the syrup. Use platinum-cured silicone or PTFE-lined tubing for the fixed runs. Use PTFE-lined tubing in the pump only if the pump maker specifies it. Do not use standard vinyl tubing.
- Check all parts in contact with liquid. Include the seals, valve components, and dip tubes. Get supplier documentation for contact with the syrup's acids and essential oils, and with the cleaning products. Check the parts during prototype trials for swelling, softening, odors, and retained flavor. [European Commission food-contact guidance](https://food.ec.europa.eu/food-safety/chemical-safety/food-contact-materials/legislation_en)
- Match G-thread ports to compatible fittings and use the specified gasket or O-ring. Use a rated adapter to connect G threads to tapered pipe threads. [ISO 228-1](https://www.iso.org/standard/33777.html)
- Fit a check valve at each syrup nozzle. Point the flow arrow to the cup. Select a valve that opens at low pressure. Use a short outlet after the valve to decrease drips. Make sure that the valve opens with cold syrup. Make sure that there is access for cleaning and replacement.

### 2.2 Cleaning and service

Keep syrup at the temperature recommended for the recipe. Follow the storage instructions for the syrup.

Keep the tubes, valves, and outlets removable. Remove unused tube branches. Syrup can stay in these branches. Document how to clean, flush, sanitize, and drain each line. Follow the cleaning product instructions for material compatibility and contact time.

Put a removable drip tray below the cup. Keep condensation and leaks away from the wiring. Use 3D-printed parts only for supports, mounts, and covers outside the liquid paths.

## 3. Sparkling water delivery

| Function | Syrup-only dispenser | Dispenser with integrated carbonation |
| --- | --- | --- |
| Water source | Cold bottled sparkling water or water made in a separate countertop carbonator | Chilled drinking water and a rated stainless-steel beverage carbonator |
| Water dose | Measure the water. Put the measured volume into the cup. | Measure the water with a flow meter or a calibrated valve. Supply the water through a separate outlet. |
| Standard water volume | 208 mL | 208 mL |
| Control | The flavor button operates only the selected syrup pump. | The controller operates the selected syrup pump and the water valve. Keep the valve closed when the carbonator is unavailable or reports a fault. |

### 3.1 Integrated carbonator

The carbonator is a separate module. Keep its pressure system separate from the syrup lines and follow the carbonator manufacturer's requirements for each connection.

- **Water into the tank.** A high-pressure water pump feeds chilled drinking water from a cleanable reservoir into the tank. Use the specified level controls, low-water protection, and backflow prevention devices. A connection to a drinking water main requires an approved backflow prevention design.
- **Gas into the tank.** Attach the food-grade carbon dioxide (CO₂) cylinder to its support. Use a compatible regulator, rated gas tubing, and the specified backflow protection. Connect the gas line to the specified gas inlet. Use the specified independent pressure relief device. Keep its discharge path clear.
- **Water to the cup.** Use pressure-rated beverage tubing and a food-contact solenoid valve that closes when power is removed. Connect the water line to the water outlet. Check the water volume and foam at different pressures in the operating range.
- **Control connections.** Use the module controls to fill the tank and prevent pump damage. Use a protected valve output from the controller. If the module has a ready or fault signal, connect that signal to the controller. Make sure that there is sufficient water before dispensing. Include all loads that can operate at the same time in the calculation for the power supply.
- **Installation review.** Have a qualified installer check the pressure system, room ventilation, and the requirements for gas detection. Follow the manufacturer's procedures for leak checks, pressure relief, and service. [DGUV guidance on beverage dispensing systems](https://publikationen.dguv.de/regelwerk/dguv-regeln/1020/verwendung-von-getraenkeschankanlagen)

## 4. Power and controls

An enclosed external adapter supplies 12 V or 24 V DC through a fuse at the dispenser input. Select pumps and, if fitted, compatible carbonator loads for the chosen supply voltage. Use a step-down converter to supply the voltage specified for the controller board. The voltage is 5 V or 3.3 V, depending on the board.

Use motor and valve drivers that match the controller's signal voltage and the load current. Use the specified protection for a driver that switches a brushed motor or solenoid directly. The protection limits voltage spikes when the driver switches off the load. Keep the motor and valve return wires away from the controller signal return wires. Follow the driver documentation for ground connections.

### 4.1 Calculate the power supply current

| Load | What to check |
| --- | --- |
| Two syrup pumps | Only one pump operates at a time. Use the operating current, starting current, and stalled-motor data. Check flow with cold syrup. The target is 300 to 500 mL/min per pump. |
| Controller and step-down converter | Use peak power for the board and attached devices, including the radio if used. Use the lowest converter efficiency expected in service. |
| Carbonator water pump | Count the operating and starting current if the pump can fill the tank during dispensing. |
| Carbonator valve, meter, and controls | Include valve opening and holding current and the current for the meter and control electronics. If the manufacturer supplies a combined module, include each load one time. |

Calculate the current that the step-down converter draws from the adapter. Use the total power for the controller and all devices connected to the converter. Write the converter efficiency as a decimal, such as 0.85 for 85%.

`Converter input current (A) = total power (W) / (adapter voltage (V) × converter efficiency)`

| Example for a 12 V syrup-only dispenser | Current from adapter |
| --- | ---: |
| One pump during operation | 2.00 A |
| One pump while starting | 3.00 A |
| Controller and attached devices at 5 V and 0.50 A through a converter with 85% efficiency | 0.25 A |
| Total during operation | 2.25 A |
| Total while starting | 3.25 A |
| Operating current with 25% margin | 2.81 A |

A 12 V, 4 A adapter is an option for these example loads. For the actual components, add the current for all loads that can run at the same time. Check that the adapter can supply the maximum continuous current and the maximum starting current.

Include the voltage drop in the wiring. Select wire, connectors, drivers, and fuses for the measured loads and fault limits. Use fuses that do not open during a usual start. They must open before excess current damages the wiring. The refrigerator uses its own original power connection.

### 4.2 Buttons and output behavior

Each flavor has a momentary button.

- Push the button momentarily to dispense one serving.
- Hold the button to fill the selected line with syrup and remove air. Release the button to stop the pump. Set a maximum time for this operation.
- Push the button in the specified sequence to start calibration mode. Specify the sequence and timing during firmware development. Prevent dispensing until the controller identifies the sequence.
- Operate only one syrup pump at a time. When the controller starts or resets, keep the pumps off and the water valve closed. Ignore new serving requests during a dose. Include a stop command. Limit the pump operating time if a button stays in the pushed position.

## 5. Serving size and pump calibration

The standard 250 mL serving uses 42 mL syrup and 208 mL sparkling water. This is the rounded value for five parts water to one part syrup. Use the dilution for the syrup recipe if it differs from the standard setting. LabCoatz's Red Bull-style recipe specifies four parts water to one part syrup. For a 250 mL serving, use 50 mL of syrup and 200 mL of water. [LabCoatz Red Bull-style recipe](https://www.youtube.com/watch?v=7pTqGJ3KSLE) · [LabCoatz Coca-Cola-style recipe](https://www.youtube.com/watch?v=TDkH3EbWTYc)

For a different recipe, count the parts of water for one part of syrup. Calculate the volumes as follows.

`Syrup volume = serving volume / (1 + parts of water)`

`Water volume = serving volume - syrup volume`

### 5.1 Measure the flow of cold syrup

Calibrate each flavor separately. Cold syrup can flow more slowly. Container height, tube wear, and the pressure needed to open the check valve also affect the dose. Measure the flow with chilled syrup and all the parts in place.

1. Record the recipe or batch, syrup temperature, fill level, and tubing configuration. Fill the line with syrup. Continue until no air bubbles come out of the outlet.
2. Measure syrup density in grams per milliliter. Weigh a known volume of syrup at the operating temperature. Subtract the empty container's mass. Divide the syrup mass by the syrup volume.
3. Put the empty cup on the scale. Set the scale to zero. Dispense a dose of syrup close to the target volume. Wait a specified time for the last drops.

   Record the pump operating time in seconds. Record the syrup mass in grams. Do these steps again with the same wait time for each measurement.
4. Calculate the dose volume and flow rate for each trial. Use the average flow rate to calculate the next pump operating time.

   ```text
   Measured volume (mL) = syrup mass (g) / density (g/mL)
   Flow rate (mL/min) = 60 × measured volume (mL) / trial operating time (s)
   Target operating time (s) = 60 × target syrup volume (mL) / average flow rate (mL/min)
   ```

   For example, the pump supplies 45.0 g of syrup in 6.0 seconds. At 1.25 g/mL, the dose is 36.0 mL and the flow rate is 360 mL/min. At that rate, use an operating time of 7.0 seconds for the first check at 42 mL.

5. Measure more than one dose at the calculated time. Do the measurements with full containers and with a low syrup level. Do the measurements at different temperatures in the operating range.

   One flow rate can give errors at different dose volumes. If the measurements show the same errors again, measure the volume at different pump operating times. Fit a straight line to the results. Use the slope as the flow in mL/s. Use the intercept as the fixed volume offset.

   Subtract the offset from the target volume. Divide the result by the slope. Check the new operating time with measured doses.
6. Record the setting for each flavor after the dose checks. Calibrate again when changes to the recipe, temperature, or parts can change the dose.
