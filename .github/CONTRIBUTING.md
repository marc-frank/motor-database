# How to Contribute

Thanks for helping! The database is a folder of plain JSON files, one per motor model. You can add or fix a motor straight from your browser on GitHub — no spreadsheets, no tools to install.

- [Fix or complete a motor](#fix-or-complete-a-motor)
- [Add a motor](#add-a-motor)
- [Request motors without editing](#request-motors-without-editing)
- [Working locally](#working-locally)
- [File format](#file-format)
- [Data rules](#data-rules)

## Fix or complete a motor

1. On the [website](https://marc-frank.github.io/motor-database/), click the motor and then **Edit on GitHub** in its details panel. This opens the motor's file in GitHub's editor.
2. Change or fill in the values (see [Data rules](#data-rules)). Leave anything you don't know as `""`.
3. Click **Commit changes…** and then **Propose changes**. GitHub forks the repository for you and opens a pull request.

A check runs on every pull request and tells you if something in the file is off (a typo in a field name, a missing comma, …).

## Add a motor

1. Search the website first to make sure the motor isn't listed yet. Different KV versions of a motor are **not** separate motors: they all go in one file.
2. Open the manufacturer's folder in [`motors/`](../motors). If the manufacturer is new, open `motors/` itself.
3. Click **Add file → Create new file** and name it after the motor, e.g. `F60_PRO_V.json` (for a new manufacturer: `New_Manufacturer/F60_PRO_V.json`). Use letters, numbers, `.`, `-` and `_`; replace spaces with `_`.
4. Paste in the contents of [`templates/motor.json`](../templates/motor.json) and replace the example values. Remove the `Per-KV Values` block if nothing differs between KV versions.
5. Commit and propose the change as above.

Adding a whole manufacturer at once? It's fine to put several motor files in one pull request.

## Request motors without editing

If you'd rather not edit files, [open an issue](https://github.com/marc-frank/motor-database/issues/new/choose) with links to the product pages and someone will add them.

## Working locally

If you have Git and Python 3 (no packages needed):

```bash
git clone https://github.com/<you>/motor-database.git
cd motor-database
python3 scripts/motordb.py validate   # check every file in motors/
python3 scripts/motordb.py build      # also write database.json/.csv and motors.html
python3 -m http.server                # preview at http://localhost:8000
```

For bulk changes across many motors, edit the JSON files directly or write a small script over `motors/*/*.json`, then run `validate` before committing.

`database.json`, `database.csv` and `motors.html` (a JavaScript-free table) are not part of the repository: they are generated from `motors/` every time the site is deployed from `main`, and published next to the website.

## File format

```
motors/
├── T-Motor/
│   ├── F60_PRO_V.json
│   └── P2207_V3.json
└── iFlight/
    └── XING2_2207.json
```

- **Folder:** the `Manufacturer` value with spaces and special characters replaced by `_`. The check tells you if a file is in the wrong folder.
- **Sub-brands** get their own folder and `Manufacturer` value, even when a parent company sells them (Spektrum, Dynamite and E-flite are Horizon Hobby brands; PULSAR is a Pichler brand).
- **File name:** the motor name in the same style. It only has to be unique and readable; the website uses the file's contents.
- **Fields:** every file has all the fields from [`motor.schema.json`](../motor.schema.json), in the order of the template. Unknown values are `""`. `Manufacturer` and `Link` are required.
- **All values are strings** (`"22.0"`, not `22.0`), except `KV (RPM/V)`.
- **`KV (RPM/V)`** lists every KV version the motor is sold in, e.g. `["1950", "2800"]`, or `[]` if unknown. The website shows one row per KV.
- **`Per-KV Values`** (optional) holds values that differ between KV versions, typically internal resistance, weight, price or a separate product link. Leave the shared field `""` when it is set per KV:

```json
"Internal Resistance (mΩ)": "",
...
"Per-KV Values": {
    "1950": { "Internal Resistance (mΩ)": "65.0" },
    "2400": { "Internal Resistance (mΩ)": "50.0" }
}
```

- **New fields** are added to `motor.schema.json` and to every motor file in the same pull request (please open an issue first to discuss).

## Data rules

Consistent values keep sorting and filtering on the website working.

### Numbers with a unit (mm, g, mΩ, …)

- Only digits and a `.` as decimal separator, with at least one decimal place. No unit, no `~`, `<` or `>`.
- If you aren't sure of a value, leave it `""` rather than estimating your own.
- A value the maker publishes as approximate ("~30 g", "around 29 g") is still the published value: enter the number. A bound ("< 30", "max 6S", "55 mm～") is not a value.
- `"not published"` means the field was looked for in the maker's pages, spec sheets, drawings, photos and retailer listings and isn't published anywhere. Any field (and an unknown KV list, `["not published"]`) can carry it. Replace it with the real value if you find a source.

| ❌ | ✅ |
| --- | --- |
| `22` | `22.0` |
| `7mm` | `7.0` |
| `~30` (maker's own figure) | `30.0` |
| `<30` (a bound) | `""` or `"not published"` |

### Price

- In US dollars, two decimal places, digits and `.` only.
- The international price: what a buyer outside the US pays in the maker's store (some stores charge US visitors more). Convert other currencies to USD.
- If the motor is only sold in sets, divide by the number of motors in the set.

| ❌ | ✅ |
| --- | --- |
| `20,9` | `20.90` |
| `$20.99` | `20.99` |

### KV

- One list item per KV version, digits only. Keep decimals the maker publishes (`"10.14"`); don't round them.
- If the maker publishes a back-EMF constant instead, KV = 1000 / Ke (Ke in V/krpm, as published).
- If the maker publishes only the no-load speed at a voltage, KV = speed ÷ voltage, to one decimal (7000 rpm at 72 V → `"97.2"`). Not for geared motors whose speed is measured after the gearbox.

| ❌ | ✅ |
| --- | --- |
| `"1550/1950/2550"` | `["1550", "1950", "2550"]` |
| `["1550 KV"]` | `["1550"]` |

### Voltage, current and power ratings

- **`Rated Voltage (V)`**: the rated or nominal operating voltage, a number such as `"48.0"`, or the range the maker gives: `"24.0-48.0"`.
- **`Cell Count (S)`**: the LiPo cell count a hobby motor is rated for, a whole number or a range: `"6"`, `"4-6"` (from "4-6S" or "Lipo cells: 4-6S"). Fill it as published; don't convert it to or from `Rated Voltage (V)`.
- **`Continuous Current (A)`** and **`Continuous Power (W)`**: the rated or maximum continuous values.
- **`Peak Current (A)`** and **`Peak Power (W)`**: the peak, burst or "max" values. Store the number as published, whatever its duration (FPV makers' "max current" is usually a few seconds; industrial makers' peak is often 1-3 s). If the maker states the duration, mention it in the pull request, not in the value.
- FPV and RC makers often publish only a "max current" and "max power": that's the peak pair. Use the continuous fields only for values the maker calls continuous or rated.
- These usually differ per KV, so set them in `Per-KV Values` when they do.

| ❌ | ✅ |
| --- | --- |
| `Cell Count (S)`: `"4-6S"` | `"4-6"` |
| `Rated Voltage (V)`: `"24-48 V"` | `"24.0-48.0"` |
| `Peak Current (A)`: `"45A (10s)"` | `"45.0"` (duration in the pull request) |

### Back-EMF and torque

`KV (RPM/V)` stays the field for comparing motors. Many industrial, robotics and EV makers publish a back-EMF constant (Ke) or torque constant (Kt) instead of, or as well as, KV. Store those as published, in their own fields:

- **`Back-EMF Constant (V/krpm)`**: Ke, line to line, in volts per 1000 rpm. mV/rpm is the same number; V/(rad/s) is multiplied by 104.72. Only change the unit like this: never convert between RMS and peak, and never fill it by inverting KV, or KV by inverting it.
- **`Back-EMF Basis`**: `RMS` or `Peak` (amplitude), whichever the maker states for the line-to-line value. Set it whenever the constant is set; if the maker doesn't say, leave the constant's basis `""` and mention it in the pull request.
- **`Torque Constant (Nm/A)`**: Kt in Nm/A (mNm/A ÷ 1000), as published.
- **`Rated Torque (Nm)`**: the rated or continuous torque. **`Peak Torque (Nm)`**: the peak or maximum torque. For a geared motor, the torque at the output shaft if that's what the maker gives; say which in the pull request.
- These usually differ per winding, so set them in `Per-KV Values` when they do.

| ❌ | ✅ |
| --- | --- |
| `"6.8 Vrms/krpm"` | `Back-EMF Constant (V/krpm)`: `"6.8"`, `Back-EMF Basis`: `"RMS"` |
| `Torque Constant (Nm/A)`: `"65 mNm/A"` | `"0.065"` |
| Ke computed from KV | `""` |
### Winding Type

- The termination first, then the wire, comma-separated; either part alone is fine.
- Termination: `Delta` or `Wye`, optionally with turns, e.g. `Delta (10D)`, `Wye (7T 4Y)`.
- Wire: `Single Strand`, `Multi Strand`, `Flat Wire` or `Strip`.
- Examples: `"Delta (10D), Multi Strand"`, `"Wye"`, `"Single Strand"`.

### Weight

- If the maker publishes one weight and the motor has no cable to subtract (terminal studs, plug on the housing, sealed drive units), put it in both weight fields.

### Counts

- Whole numbers, e.g. `Number of Mounting Screws`: `"4"`, not `"4.0"`.

### Pole Count

- The number of magnet poles, not pole pairs: a maker's "7 pole pairs" is `"14"`.
- Fill it whenever the maker gives the poles, even if the slot count (and so `Stator Configuration`) isn't published.
- When `Stator Configuration` is set, the pole count is its `P` number (`12N14P` → `"14"`). The check rejects a `Pole Count` that doesn't match it.

| ❌ | ✅ |
| --- | --- |
| `"7"` (pole pairs) | `"14"` |
| `"14P"` | `"14"` |

### Application

What the motor is made for, as the maker markets it (product category, series page, URL path). One or more of these values, comma-separated, primary first:

| Value | For |
| --- | --- |
| `FPV Drone` | FPV quads, cinewhoops, toothpicks, long-range FPV |
| `Multirotor` | Larger UAV, industrial, heavy-lift and agricultural multicopters |
| `RC Airplane` | Fixed-wing, gliders, EDF, 3D planes |
| `RC Helicopter` | Helicopters |
| `RC Car` | Cars, trucks, crawlers |
| `RC Boat` | Model boats |
| `Gimbal` | Camera gimbals |
| `Robotics` | Robot joint actuators, frameless kits for robot joints |
| `Industrial` | Automation and servo motors, frameless torque motors, medical, fans |
| `E-bike` | E-bike hub and mid-drive motors |
| `Personal EV` | Electric skateboards, scooters, go-karts |
| `Electric Vehicle` | Cars, motorcycles, motorsport, in-wheel motors |
| `Electric Aircraft` | Manned aircraft and eVTOL propulsion |
| `Marine` | Outboards, inboards, pod drives |

Example: `"RC Airplane, Multirotor"`. The check rejects other values; open an issue to propose a new one.

### Insulation, temperature, IP rating and cooling

- **`Enamel Type`** is the wire's enamel or coating material only (e.g. `Polyimide`). An insulation class or temperature rating goes in the fields below, not here.
- **`Insulation Class`**: the thermal class of the winding insulation (IEC 60085), one of `A`, `E`, `B`, `F`, `H`, `N` (200 °C), `R` (220 °C) or `250`. Use the letter for the 200 and 220 °C classes; a maker's "class C (220 °C)" is `R`.
- **`Max Winding Temperature (°C)`**: the highest rated winding or winding-wire temperature, a number such as `"180.0"`. Fill it only with a temperature the maker states; don't derive it from the insulation class.
- **`IP Rating`**: the ingress protection code as published, `IP` and two characters (a digit or `X`), plus `K` for the ISO 20653 road-vehicle ratings: `IP65`, `IPX7`, `IP69K`, `IP6K9K`. Several codes are comma-separated: `"IP65, IP67"`. "Waterproof" without a code isn't a rating.
- **`Cooling`**: one or more of `Air` (including fan-cooled and open motors cooled by the propeller's airflow), `Liquid` (water or coolant jacket), `Oil`, `Conduction` (heat leaves through the mount), comma-separated, primary first. A motor sold in air- and liquid-cooled versions gets the value of the version in its file.

| ❌ | ✅ |
| --- | --- |
| `Enamel Type`: `"Polyimide, class H"` | `Enamel Type`: `"Polyimide"`, `Insulation Class`: `"H"` |
| `Max Winding Temperature (°C)`: `"180 °C"` | `"180.0"` |
| `IP Rating`: `"IP 67"` | `"IP67"` |
| `Cooling`: `"water cooled"` | `"Liquid"` |
### Sensors and integrated controller

They tell apart versions of a motor that differ in what's built in, which changes its weight, price and connectors. A motor sold with and without a sensor or drive gets one file per version, as the maker lists them.

**`Sensors`**: `none` for a sensorless motor, otherwise one or more of these, comma-separated:

| Value | For |
| --- | --- |
| `Hall` | Hall-effect sensors for commutation ("sensored" RC motors usually have these; fill it when the maker says Hall) |
| `Encoder` | Incremental encoder (optical, magnetic, …) |
| `Absolute Encoder` | Single- or multi-turn absolute encoder |
| `Resolver` | Resolver |
| `Thermistor` | Winding temperature sensor (NTC, PTC, KTY, PT1000) |

A detail may follow in parentheses: `"Hall, Encoder (incremental, 4096 cpr)"`, `"Absolute Encoder (17-bit), Thermistor (KTY84)"`. The check looks at the words before the parentheses only.

**`Integrated Controller`**: electronics built into the motor housing, one of `none`, `ESC` (hobby speed controller), `Servo Drive` (closed-loop position/speed drive), `Inverter` (traction and high-power drives), `Motor Controller` (other built-in speed or motion controllers), optionally with a detail in parentheses: `"Servo Drive (CANopen)"`. A separate controller sold alongside the motor is `none`.

| ❌ | ✅ |
| --- | --- |
| `Sensors`: `"sensorless"` | `"none"` |
| `Sensors`: `"Hall sensors"` | `"Hall"` |
| `Sensors`: `"4096 cpr encoder"` | `"Encoder (4096 cpr)"` |
| `Integrated Controller`: `"CANopen drive"` | `"Servo Drive (CANopen)"` |
### Outer dimensions

The motor's outside size, for fitting it into a design. Numbers in mm like any other unit field.

- **`Outer Diameter (mm)`**: the largest diameter of the housing, can or bell (not the stator). For a motor with a square flange (NEMA 17/23/34 and other square-housing servo motors), the flange width across the flats.
- **`Length (mm)`**: the motor body along the shaft axis, from the mounting face or base to the end of the can or housing, without the shaft.
- **`Overall Length (mm)`**: the full length including the protruding shaft (and a rear shaft, if any).
  If the drawing gives the body and the shaft separately but no total, add them (54.8 body + 14.35 shaft → `"69.15"`).
- Take them from the maker's drawing or spec table. Don't read them off a model number: FPV codes such as `2207` are stator sizes, and RC can codes such as `2836` are only a naming convention.

| ❌ | ✅ |
| --- | --- |
| `Outer Diameter (mm)`: `"Ø28"` | `"28.0"` |
| `Length (mm)` from the name `2836` | the drawing's value, or `""` |
### Gear Ratio

- The reduction of a gearbox built into the motor or actuator, as `"N:1"`: how many turns the motor makes per turn of the output shaft. `N` is a whole or decimal number, as published: `"9:1"`, `"6.33:1"`.
- `"1:1"` means direct drive (no gearbox), as with nearly all drone, gimbal and airplane outrunners.
- A maker's "1:9", "i=9" or "reduction 9" is `"9:1"`.
- When the gearbox is optional or sold in several ratios, give each ratio its own motor file (or set it per KV if the KV differs), as the maker lists them.
- Specs measured at the gearbox output (output speed, "KV after reduction", output torque) aren't the motor's own values: `KV (RPM/V)` is the motor's KV.

| ❌ | ✅ |
| --- | --- |
| `"1:9"` | `"9:1"` |
| `"9"` | `"9:1"` |
| `"direct drive"` | `"1:1"` |

### Link

- The manufacturer's product page for this motor (not a reseller), if there is one.

### Image

A direct link to an image from the manufacturer's product page:

- Ideally a single motor, with good contrast against the background.
- Wires and connector visible, and the included screws, if such a photo exists.
- Otherwise pick the photo that shows the motor from the most angles.
