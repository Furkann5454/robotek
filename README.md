# FATIH ROBOTEK
[Mission launchers](ROBOTEK/) · [Flight settings](fatih_robotek/ayarlar.py) · [Field logs](docs/) · [Tests](tests/)

Python flight software using DroneKit and MAVLink to manage autonomous flight, landing, and return-to-HOME missions across four targets. Both mission workflows share the same field configuration.

| Launcher | Landing method | Target sequence | Laps |
| --- | --- | --- | --- |
| [ArduPilot LAND](ROBOTEK/Robotek_Ardupilot_Land.py) | Direct LAND | 1 -> 2 -> 3 -> 4 | 4 |
| [SimpleGoto](ROBOTEK/Robotek_Simplegoto_land.py) | Descend in GUIDED, then LAND | 1 -> 2 -> 3 -> 4 | 3 |
| [Alternative starts](ROBOTEK/Inemezsek/) | Direct LAND | Four targets starting from the selected point | 3 |

After each target, the vehicle returns to HOME. For example, `uce_basarisiz_inis.py` visits targets 3, 4, 1, and 2 in order. Alternative startup scripts are run separately by the operator.

## Mission Flow

```mermaid
flowchart LR
    START["Connect & Config (ayarlar.py)"] --> PRE["GPS & EKF Check (hazirlik.py)"]
    PRE --> OP{"Operator: press 'b'"}
    OP --> TO["Takeoff (seyir.py)"]
    TO --> NAV["Fly to Target 1 -> 2 -> 3 -> 4"]
    NAV --> LAND{"Landing Profile (inis/)"}
    LAND -->|"ArduPilot"| L1["Direct LAND"]
    LAND -->|"SimpleGoto"| L2["GUIDED Descend -> LAND"]
    L1 --> KEY{"5s Window: 'r' retry / 'h' HOME"}
    L2 --> HOME["Return to HOME (RTL / LAND)"]
    KEY --> HOME
    HOME --> NEXT{"Next Lap?"}
    NEXT -->|"Yes"| TO
    NEXT -->|"Done"| END["Mission Complete"]
```

## Where to start in the code

| Topic | File |
| --- | --- |
| Connection string, coordinates, flight thresholds | [ayarlar.py](fatih_robotek/ayarlar.py) |
| Connection, routing, and lap loop | [uygulama.py](fatih_robotek/uygulama.py) |
| GPS/EKF checks, HOME, MAVLink commands | [hazirlik.py](fatih_robotek/hazirlik.py) and [arac.py](fatih_robotek/arac.py) |
| Takeoff, target approach, and stabilization | [seyir.py](fatih_robotek/seyir.py) and [konum.py](fatih_robotek/konum.py) |
| Altitude/distance checks, RTL and LAND decisions | [guvenlik.py](fatih_robotek/guvenlik.py) |
| Target sequence and operator controls | [gorevler/](fatih_robotek/gorevler/) and [operator.py](fatih_robotek/operator.py) |
| Landing strategies | [inis/](fatih_robotek/inis/) |
| GPS sampling | [GPS launcher](GPS_Alma/GPS_Al.py) and [gps.py](fatih_robotek/gps.py) |

Legacy scripts live in [Yedekler/](Yedekler/) and raw field measurements live in [docs/saha_konumlar.txt](docs/saha_konumlar.txt). Active missions read coordinates directly from `ayarlar.py`.

## Local check

A POSIX terminal is required for keyboard input. From the repository root in a DroneKit-compatible Python environment, install dependencies and run unit tests without connecting to a vehicle:

```bash
python3 -m pip install -r requirements.txt
python3 -m unittest discover -s tests -v
```

## Before running

- Launchers connect to the real vehicle address by default. Double-check connection string, HOME, and target coordinates, and validate in a simulator first.
- Do not copy a launcher script alone; keep the repository directory layout and `fatih_robotek/` package alongside it.
- After connecting, press `b` to start the mission. In the direct LAND workflow, pressing `r` within five seconds after landing retries the same target, and `h` selects HOME again.
- Even if a lap fails, the outer loop may continue to the next lap. `Ctrl+C` closes the connection without changing flight mode.
- If a GPS reading is missing, the ArduPilot navigation loop waits for a new fix. SimpleGoto does not include the same wait check, and DISARM checks during takeoff differ between the two profiles.
