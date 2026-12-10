# OpenFountain

OpenFountain is an open-source countertop soda dispenser for homemade Red Bull-style and Coca-Cola-style syrups. Each flavor has its own pump and outlet. The syrup and water mix in the cup. This is a post-mix dispenser.

The first prototype will dispense **42 mL of syrup**. Add **208 mL of cold sparkling water** for a 250 mL drink. The bottles stay in a separate refrigerator or chilled compartment.

A later version will add a carbonator and a separate water outlet. The syrup connections also accept bag-in-box pouches and other containers with the correct adapter.

The design still needs a prototype. See the [roadmap](ROADMAP.md) for the open tasks.

## System diagram

Solid lines show liquid flow or electrical power. Dotted lines show control signals.

```mermaid
flowchart LR
    subgraph Storage["Chilled syrup storage"]
        R["Red Bull-style syrup"]
        C["Coca-Cola-style syrup"]
    end

    subgraph Head["Countertop dispenser unit"]
        UI["Two flavor buttons"]
        CTRL["Controller and pump drivers"]
        RP["Syrup pump 1"]
        CP["Syrup pump 2"]
        RT["Outlet 1 with check valve"]
        CT["Outlet 2 with check valve"]
        UI -.-> CTRL
        CTRL -.-> RP
        CTRL -.-> CP
        RP -->|Syrup| RT
        CP -->|Syrup| CT
    end

    R -->|Syrup| RP
    C -->|Syrup| CP
    RT -->|Syrup| Cup["Cup"]
    CT -->|Syrup| Cup
    ManualWater["Cold sparkling water"] -->|Add by hand| Cup
    IntegratedWater["Planned upgrade: carbonator and water valve"] -->|Sparkling water through separate outlet| Cup
    CTRL -.-> IntegratedWater
    DC["External DC power adapter"] -->|Power| CTRL
```

## Safety

- **WARNING. Food contact.** Use parts with supplier documentation for the syrup and cleaning products. Check the permitted temperature and contact time.

  Do not use 3D-printed parts in the liquid paths. Clean and sanitize all parts in contact with the drinks. Follow the storage instructions for each syrup. Contaminated syrup can cause illness. [European Commission food-contact guidance](https://food.ec.europa.eu/food-safety/chemical-safety/food-contact-materials/legislation_en)
- **WARNING. Pressurized carbon dioxide (CO₂).** Attach the cylinder to a support in the vertical position. Use a rated tank, compatible pressure components, a regulator, and independent pressure relief. A gas leak can cause a dangerous concentration of CO₂ in the room. Before use, have a qualified installer check the pressure system, the ventilation, and the need for CO₂ detection. [DGUV guidance on beverage dispensing systems](https://publikationen.dguv.de/regelwerk/dguv-regeln/1020/verwendung-von-getraenkeschankanlagen)
- **WARNING. Electrical power.** Disconnect the power supply before servicing. Contact with mains voltage can cause electric shock. Use an enclosed external adapter that supplies low-voltage direct current (DC). Keep mains wiring outside the dispenser.

  Keep the wiring dry. Install a fuse at the DC input. Use the original mains connection for the refrigerator.

## Repository layout

| Path | Contents |
| --- | --- |
| [docs/](docs/ARCHITECTURE.md) | Fluid paths, electrical design, and the method for measuring syrup doses |
| [bom/](bom/BOM.md) | Parts list, supplier information to collect, and cost targets |
| [ROADMAP.md](ROADMAP.md) | Development milestones and checks |
| `hardware/` | Planned schematics, wiring diagrams, and connector pin assignments |
| `firmware/` | Planned controller software and calibration settings |
| `cad/` | Planned OpenSCAD enclosure and mounting models |
