# Pneumatic Air-Brake Relay Valve — Parametric Design

A fully **parametric, skeleton-driven design** of a **pneumatic air-brake relay valve**,
built in **PTC Creo Parametric** and driven by **Mathcad** calculation worksheets. A single
set of design inputs in Mathcad flows through to the CAD model, so changing a pressure or a
bore diameter regenerates the whole valve. The project also includes reusable Mathcad→Creo
generators for the **return spring** and a **spur gear**.

**Author:** Momin Ali Khan — Mechanical Design Engineer
(SOLIDWORKS CAD Design Associate; Creo Parametric)

---

## What a relay valve does

In a heavy-vehicle air-brake system, the relay valve sits close to the brake chambers. It
takes a small **control signal** pressure from the driver's brake valve and uses it to
rapidly deliver (or exhaust) full **supply** pressure from a nearby reservoir to the brake
chambers. This shortens the air path and speeds up brake application and release. The core
mechanism is a **relay piston** driving an **inlet poppet** against a **return spring**,
with an **exhaust lap** that vents the chambers when the control signal drops.

---

## Design approach — one source of truth

The design is organised so that **only one block of numbers is ever edited** — the global
design drivers in the Mathcad worksheet. Everything else (interface dimensions, per-part
features, the dome cover, the assembly checks) is computed from those drivers through Creo
relations.

```
Mathcad worksheet (design drivers)
        │  outputs
        ▼
Creo skeleton model (global parameters + published references)
        │  copy-geometry
        ▼
Component parts (housing, piston, poppet, spring, dome) — per-part relations
        │
        ▼
Assembly-level interface checks (fit / travel / mating verified TRUE)
```

### Key global design drivers (from the calculation worksheet)

| Parameter | Value | Meaning |
|---|---|---|
| Supply pressure `p_s` | 8.5 bar | reservoir supply |
| Delivery pressure `p_d` | 8.0 bar | delivered to chambers |
| Seat bore `SEAT_DIA` | 18 mm | inlet seat |
| Poppet stem `STEM_DIA` | 14 mm | balance stem |
| Valve lift `VALVE_LIFT` | 1.2 mm | poppet full lift |
| Relay piston `PISTON_DIA` | 50 mm | main piston |
| Piston stroke | 2.2 mm | piston travel |
| Return spring | Ø1.6 wire, Ø12 coil, 6 coils, 18.7 mm free | poppet return |
| Body wall / boss wall | 4 mm / 6 mm | shell thickness |
| Ports | 12 mm supply/delivery, 8 mm control | port bores |
| Flange / bolts | 14 mm thick, 4 × M8 | mounting |

Derived interface parameters (bore, envelope, chamber height, internal stack, dome height,
overall length, bolt pitch circle) recompute automatically, and the assembly enforces checks
such as *piston fits bore*, *spring fits in bore*, *poppet travel < stroke*, and *dome mates
housing top with a shared bolt pattern*.

---

## Repository structure

```
relay-valve-parametric-design/
├── README.md
├── LICENSE
├── .gitignore
├── Pneumatic air break/
│   ├── Creo/        # skeleton-driven Creo assembly + parts (.asm, .prt)
│   ├── Mathcad/     # Relay_Valve_Design_Worksheet.mcdx (design driver sheet)
│   ├── Drawing/     # VM-AV01-001.dwg production drawing
│   ├── FEA/         # structural checks
│   └── Docs/
├── Professional Design Engineer/
│   ├── Relay_Valve_Design_Worksheet.mcdx / ...v2.mcdx
│   ├── master_valve_relations.txt      # full parametric scheme (Creo relations)
│   ├── dome_relations.txt              # torispherical dome cover relations
│   ├── Spur_Gear_Creo_Relations.txt    # gear relations + involute curve
│   ├── Spring_Design_Calculator.mcdx / Spring_Design_Optimizer.mcdx
│   ├── Spur_Gear_Design_Generator.mcdx
│   ├── Relay_Valve_Calculations.xlsx
│   ├── design guides & parametrization docs (.docx, .pdf)
│   └── reference images (model tree, param map, section views, logic)
└── Spring Design worjksheet V001.mcdx
```

---

## The Mathcad ↔ Creo live link

The worksheets are wired to Creo so the model tracks the maths:

- **Relay valve:** `master_valve_relations.txt` holds the complete parametric scheme —
  global drivers, derived interface parameters, per-part relations for the housing, relay
  piston, inlet poppet, and return spring, and the assembly interface constraints.
- **Dome cover:** `dome_relations.txt` builds a **torispherical** top cover (straight neck +
  crown arc, constant wall) whose inner cavity is sized to clear the internal mechanism, with
  the outer contour offset by the wall thickness.
- **Spur gear:** `Spur_Gear_Design_Generator.mcdx` feeds Creo via
  `Spur_Gear_Creo_Relations.txt` — module, tooth counts, pitch/base/tip/root diameters,
  centre distance, and an **equation-driven involute** tooth flank.

In Creo: **File ▸ Prepare ▸ Mathcad Analysis**, point it at the worksheet, and map the
worksheet output aliases to Creo parameters. Change an input in Mathcad → the worksheet
recomputes → Creo regenerates the model.

---

## How to use

1. Open the relevant **Mathcad** worksheet (`.mcdx`) and edit only the design-input block.
2. Open the **Creo** assembly under `Pneumatic air break/Creo/`.
3. Ensure the Mathcad Analysis link points to the worksheet, then **Regenerate** (Ctrl+G).
4. Review the production drawing in `Pneumatic air break/Drawing/`.

---

## Tools used

- **PTC Creo Parametric** (skeleton-driven parametric modelling, equation-driven curves)
- **PTC Mathcad** (design worksheets — the single source of truth)
- Microsoft Excel (supporting calculations)

---

## License

Released under the [MIT License](LICENSE) for the documentation and worksheets. CAD models
and drawings remain the author's work — please credit if reused.
