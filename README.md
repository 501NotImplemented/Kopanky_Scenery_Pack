# Kopanky Scenery

Kopanky (Копанки), the former airfield of Kalush, Ivano-Frankivsk Region, Ukraine, for **X-Plane 12** and **Microsoft Flight Simulator 2024**. The terminal, a ruin today, is shown as it may have looked in its working years.

| | |
|---|---|
| Code | none confirmed; `XUK001H` in X-Plane 12, `UKLQ` in MSFS 2024 |
| Position | 49.068 N, 24.375 E, 919 ft |
| Runway | 11/29 concrete, 520 x 30 m |
| Stands | one on the apron by the terminal, one at the eastern end |

Do not use this scenery for real-world navigation.

## About the airfield

The airfield lies on the northern edge of Kalush, by the road to the village of Kopanky.

- **Beginnings.** It was set up by decision No. 287 of the Kalush district executive committee of 14 October 1949, on 12.96 ha of land taken from individual farms.
- **Today.** It is no longer in use as an airfield. The concrete strip remains and has been used for races and exhibitions.

When the terminal was built, and when the airfield closed, is not stated in the sources found.

**The terminal is a reconstruction.** It was modelled from an archive photograph with an An-2 on the apron and from photographs of the ruin taken in the 2020s. Its dimensions are estimated from those photographs, not measured. The equipment on the apron is typical for the An-2 and is not documented for this airfield, and the positions of the lamps are assumed. The trees around the terminal follow present-day satellite imagery.

Sources, in Ukrainian: Wikipedia articles on [Kopanky](https://uk.wikipedia.org/wiki/%D0%9A%D0%BE%D0%BF%D0%B0%D0%BD%D0%BA%D0%B8_%28%D0%9A%D0%B0%D0%BB%D1%83%D1%81%D1%8C%D0%BA%D0%B8%D0%B9_%D1%80%D0%B0%D0%B9%D0%BE%D0%BD%29) (founding) and [Kalush](https://uk.wikipedia.org/wiki/%D0%9A%D0%B0%D0%BB%D1%83%D1%88) (present use).

## Screenshots

**X-Plane 12**

![Airfield from the air: the concrete runway, the taxiway and the terminal by its apron](docs/overview.jpg)

| | |
|---|---|
| ![Terminal seen from the apron, with the two-storey block on the right](docs/terminal.jpg) | ![Terminal from the town side, with its open gallery on columns](docs/town.jpg) |
| ![Apron with the service stairs, the engine heater and an aircraft](docs/apron.jpg) | ![Gallery with yellow and blue painted walls behind the columns](docs/gallery.jpg) |
| ![An-2 ground equipment at the edge of the apron](docs/equipment.jpg) | ![Threshold of runway 11](docs/runway.jpg) |
| ![Terminal at dusk from the apron, with lit windows and a lamp over the door](docs/night.jpg) | ![Lit gallery on the town side at dusk](docs/night_town.jpg) |

The aircraft is not part of the package. The ground imagery, the fields and the more distant forests come from other add-ons (XP Map Enhancement, simHeaven).

**Microsoft Flight Simulator 2024**

![Airfield from the air: the runway, the taxiway and the terminal in its grove](docs/msfs_overview.jpg)

| | |
|---|---|
| ![Terminal seen from the apron, with trees behind it](docs/msfs_terminal.jpg) | ![Terminal from the town side, with its open gallery on columns](docs/msfs_town.jpg) |
| ![Apron with the service stairs and the engine heater](docs/msfs_apron.jpg) | ![An-2 ground equipment at the edge of the apron](docs/msfs_equipment.jpg) |
| ![Terminal at night from the apron, with lit windows and a lamp over the door](docs/msfs_night.jpg) | ![Lit gallery on the town side at night](docs/msfs_night_town.jpg) |

## Install

Download the file for your simulator from the [latest release](https://github.com/501NotImplemented/Kopanky_Scenery_Pack/releases/latest).

### X-Plane 12

1. Unpack the `Kopanky_Scenery_Pack` folder from `Kopanky_XPlane12_<version>.zip` into `X-Plane 12/Custom Scenery`.
2. Install [UA_Airfields_Library](https://github.com/501NotImplemented/UA_Airfields_Library/releases/latest) 1.0.0 or newer (2.1 GB), also into `Custom Scenery`.
3. Restart X-Plane and search for **Kopanky** or `XUK001H`. In `scenery_packs.ini` keep the airfield above simHeaven, orthophotos and meshes.

### MSFS 2024

1. Unpack the `uaairfields-airport-uklq` folder from `Kopanky_MSFS2024_<version>.zip` into the `Community` folder.
2. Restart the simulator and look for **UKLQ** on the map. No libraries are needed.

MSFS 2024 already has this airfield as UKLQ, Kalush Airport. The package replaces it and keeps that code.

If you have an older copy of the folder, replace it completely.

## Differences in the MSFS version

The MSFS version is generated from the X-Plane one, so the layout is the same. Some parts cannot be copied as they are:

| In X-Plane | In MSFS |
|---|---|
| Fences, fire extinguishers and a fuel drum of the standard X-Plane library | Similar objects from UA_Airfields_Library, or simple models made for this package, in the same places |
| Position from Esri imagery | The whole layout is moved 1.2 m west and 1.6 m south, to match the MSFS imagery |
| Trees around the terminal placed from satellite imagery | Trees of MSFS itself, with the same clearing by the terminal |
| Elevation 919 ft | 929.6 ft, to match the MSFS terrain |

Not carried over: a litter bin and the tracks in the grass. There are no taxi routes for AI and ATC in either version.

## Repository

- `X-Plane 12/Kopanky_Scenery_Pack`: the ready pack with its WED project (`earth.wed.xml`)
- `MSFS 2024/ua-airfields-uklq`: the project for the MSFS 2024 SDK. Build it with `fspackagetool ua-airfields-uklq.xml`; the built package is in the release only.

## Licence

GNU GPL version 3, see [LICENSE](LICENSE), except the third-party parts listed in [CREDITS.md](CREDITS.md).
