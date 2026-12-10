# Bill of materials

## Parts and budget

The syrup-only dispenser has a **€150** hardware target. It uses sparkling water added by hand. The dispenser with integrated carbonation has a provisional **€350** target. Record the refrigerator, external carbonator, and CO₂ cylinder separately.

Parts marked **Both** apply to either configuration. Select one container and adapter per flavor. Check the contents of the carbonator package before adding parts to the total.

Germany and the EU are the reference markets. Use metric tubing and British Standard Pipe Parallel fittings (BSPP, marked G).

Part numbers and prices are open. As you select parts, add the manufacturer, part number, supplier link, and quote date to **Notes**. Record prices with VAT and list shipping separately. Keep the supplier's food-contact documentation. See the [system architecture](../docs/ARCHITECTURE.md) for the fluid requirements.

| Part ID | Category | Component Name | Technical Specs | Quantity | Configuration | Notes |
| --- | --- | --- | --- | ---: | --- | --- |
| SYR-01 | Fluid handling | Syrup dosing pump | 12 V or 24 V DC, peristaltic, food-contact pump tube, 300 to 500 mL/min target with chilled syrup | 2 | Both | Record maximum lift from the bottle, allowed operating time, and operating and starting current. |
| SYR-02 | Fluid handling | Pump tube set | Pump-approved food-contact tubing with confirmed syrup compatibility | 2 sets | Both | Count separately if supplied with the pump. |
| SYR-03 | Fluid handling | Fixed syrup tubing | Platinum-cured silicone or PTFE-lined tubing. Inside and outside diameters in millimeters are pending. | As required | Both | Measure the length of each tube. Do not use standard vinyl. |
| SYR-04 | Fluid handling | Removable container connector | Removable, cleanable, food-contact connection. Match pump inlet tube and seals. | 2 pairs | Both | Use the same interface on both channels. |
| SYR-05 | Fluid handling | Check valve for syrup outlet | Opens at low pressure. Cleanable and applicable to syrup that contains essential oils. | 2 | Both | Check opening and drip control with cold syrup. |
| SYR-06 | Fluid handling | Syrup nozzle tip | Separate cleanable outlet with a short path after the check valve | 2 | Both | May be part of SYR-05. |
| SYR-07 | Fluid handling | Tube adapters, seals, and clamps | Match metric tube and G-thread port sizes. Use the fitting's specified seal. | As required | Both | Check seal compatibility. |
| STO-01 | Syrup storage | Bottle | Glass or food-grade polyethylene terephthalate (PET). Check the bottle dimensions against the space in the chilled compartment. | 2 | Both | Prototype container. |
| STO-02 | Syrup storage | Vented cap and dip tube | Match bottle neck and add a separate, cleanable, protected air vent | 2 sets | Both | Prototype container. |
| STO-03 | Syrup storage | Bag-in-box pouch | Food-contact pouch and matching dispensing valve | 2 optional | Both | Alternative container. |
| STO-04 | Syrup storage | Bag-in-box quick-disconnect and adapter | Match the pouch valve and SYR-04 inlet connection | 2 optional | Both | Use with STO-03. |
| STO-05 | Syrup storage | Small container assembly | Food-contact collapsible liner or rigid container with protected vent and dip tube | 2 optional | Both | Alternative container. |
| STO-06 | Chilled storage | Tabletop refrigerator or insulated chilled compartment | Room for upright bottles, fitted caps, and tube bends. Keep space to remove the bottles. | 1 | Both | Quote separately. |
| ELE-01 | Controls | Microcontroller board | ESP32 or Arduino Nano. Record supply voltage and signal voltage. | 1 | Both | |
| ELE-02 | Controls | Momentary push button | One input for each flavor. Use buttons that you can clean. | 2 | Both | |
| ELE-03 | Controls | Syrup pump driver | Two independent outputs. Match the controller signal voltage and motor current. Use protection against voltage spikes where necessary. | 2 channels | Both | Record start and fault current limits. |
| ELE-04 | Power | External DC power adapter | Enclosed adapter, 12 V or 24 V DC. Use the measured operating and starting current. | 1 | Both | 12 V, 4 A is an example for the syrup-only dispenser. |
| ELE-05 | Power | DC step-down converter | Decreases the adapter voltage to the voltage required by the controller. Check peak current. | 1 | Both | Match the selected board. |
| ELE-06 | Power | DC inlet and protection | Rated connector, input fuse, and branch protection if necessary | 1 set | Both | Select the fuse for the wiring and load. |
| ELE-07 | Wiring | Wiring and cable supports | Rated wire, connectors, terminals, and supports. Install the wiring in positions where leaks cannot reach it. | 1 set | Both | Document connector pin assignments and wire sizes. |
| MEC-01 | Mechanical | Head enclosure and mounts | Supports for pumps, tubing, valves, and electronics outside the liquid paths | 1 set | Both | Printed parts stay out of the fluid paths. |
| MEC-02 | Mechanical | Removable drip tray | Cleanable tray below the cup and clear of electronics | 1 | Both | |
| WTR-01 | Water service | Sparkling water and measure | Cold bottled or externally carbonated water. Measuring cup or a serving cup with a verified 208 mL mark. | 1 set | Syrup-only | Water is a consumable. |
| CAR-01 | Carbonation | Stainless-steel beverage carbonator tank | Rated tank with manufacturer-specified level control and independent pressure relief | 1 | Integrated carbonation | Use a matched assembly where available. |
| CAR-02 | Carbonation | Drinking water reservoir and cooling | Cleanable reservoir and a cooling method compatible with the carbonator. | 1 set | Integrated carbonation | Record cooling method. |
| CAR-03 | Carbonation | High-pressure water pump | Match carbonator pressure, water flow, and available power | 1 | Integrated carbonation | Include low-water protection. |
| CAR-04 | Carbonation | CO₂ cylinder and restraint | Beverage-grade CO₂ and a compatible upright restraint | 1 set | Integrated carbonation | Record cylinder purchase or deposit and refill terms. |
| CAR-05 | Carbonation | Regulator and gas line | Match cylinder connection, gas service, pressure ratings, and tank inlet | 1 set | Integrated carbonation | Use a regulator specified for beverage CO₂. |
| CAR-06 | Carbonation | Gas and water backflow protection | Manufacturer-specified valves or assemblies for the gas and water inlets | 1 set | Integrated carbonation | Record each device and flow direction. |
| CAR-07 | Carbonation | Water valve, line, and outlet | Food-contact solenoid valve that closes when power is removed, pressure-rated water tubing, and a separate nozzle. | 1 set | Integrated carbonation | Select parts for the specified water flow. Check foam during dispensing. |
| CAR-08 | Carbonation | Water metering | Flow meter for carbonated water, if necessary to meet the dose target | 1 optional | Integrated carbonation | Check dose accuracy across the operating range. |
| CAR-09 | Controls | Water valve and module interface | Rated solenoid driver and connections for module status and metering | 1 set | Integrated carbonation | Check controller signal voltages and electrical protection. |

## Cost worksheet

| Cost item | Syrup-only dispenser (EUR) | Dispenser with integrated carbonation (EUR) |
| --- | ---: | ---: |
| Shared dispenser hardware | Pending | Pending |
| Hardware used only in this configuration | Pending | Pending |
| Shipping | Pending | Pending |
| Dispenser subtotal | Pending | Pending |
| Fridge or chilled compartment | Pending | Pending |
| External carbonation appliance, if needed | Pending | Not applicable |
| CO₂ cylinder purchase or deposit for integrated carbonation | Not applicable | Pending |
