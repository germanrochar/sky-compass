# sky-compass

A calculator that finds the altitude and azimuth of a star for a given place, date, and time.

`star-coordinates-calculator.py` takes a catalog position in equatorial coordinates (right ascension and declination), the observer’s latitude and longitude, and a clock time. It turns those into the two angles you would use at the eyepiece: how high the object is above the horizon, and which compass direction it lies in.

## Prerequisites

- Python 3.12 or newer. The script uses only the standard library (`math` and `datetime`). There is nothing to install with pip.
- A terminal, because the program reads latitude, longitude, and time from standard input.

Check the interpreter with:

```bash
python3 --version
```

## Running the program

From this directory:

```bash
python3 star-coordinates-calculator.py
```

The program asks for four things, in order:

1. A catalog number (`1` through `5`).
2. Latitude in degrees. North is positive and south is negative. Example: `40.015` for a site just north of Denver.
3. Longitude in degrees. The formula adds this number to Greenwich sidereal time, which is the astronomical convention of **longitude positive east**. A site 105.2705° west of Greenwich is entered as `-105.2705`. The on-screen prompt currently asks for the opposite sign (positive west). Use the east-positive sign so the hour angle matches the formula below.
4. The time, in the form `YYYY-MM-DD HH:MM:SS`. A value with no offset is read as the time zone of the computer running the program, then converted to UTC. A value with an offset is converted from that offset. Example: `2026-07-15 04:00:00+00:00`.

It then prints:

- **Altitude** in degrees. `0` is the horizon, `90` is the zenith, and a negative value means the object is below the horizon.
- **Azimuth** in degrees, measured from north toward east: `0` north, `90` east, `180` south, `270` west.

### Example

Vega (`3`) from latitude `40.015`, longitude `-105.2705`, at `2026-07-15 04:00:00+00:00`:

```text
ALTITUDE: 65.77040377124165
AZIMUTH: 82.68200339346583
```

That is about 66° above the horizon, a little north of east. The same inputs on your machine should reproduce those numbers.

## What the calculation is doing

A star’s place on the sky is nearly fixed if you use coordinates tied to the celestial equator and the vernal equinox. Those **equatorial coordinates** are:

- **Right ascension** α, the angle eastward from the vernal equinox along the celestial equator. The program keeps it in degrees (`ra_degrees`). One hour of right ascension is 15°.
- **Declination** δ, the angle north or south of the celestial equator. North is positive. The program stores this as `declination_degrees`.

An observer does not see those axes. The local sky is described by **horizontal coordinates**:

- **Altitude** *a*, the angle above the geometric horizon.
- **Azimuth** *A*, the direction along the horizon.

The Earth rotates, so the same star moves across that local sky through the night. The link between the two systems is the **hour angle**: how far west of the local meridian the star is. The meridian is the north–zenith–south arc. Hour angle zero means the star is on the meridian (it is culminating). A positive hour angle means the star is already west of the meridian.

Finding the hour angle takes a clock time and a longitude, because the right ascension that is on the local meridian — the **local sidereal time** — advances a little faster than a solar clock and depends on where you stand east or west of Greenwich.

The steps in the script are:

1. Count the days from the J2000.0 epoch to the observation, in UTC.
2. Turn that interval into Greenwich mean sidereal time, then into local sidereal time by adding the longitude.
3. Subtract the object’s right ascension to get the hour angle.
4. Rotate the star’s direction into a local north, east, and up frame that depends on latitude.
5. Read altitude from the up component and azimuth from the east and north components.

## Formulas

Symbols used below match the script. Angles are in degrees until a line calls for a sine or cosine; the code converts those with `math.radians` and converts the results back with `math.degrees`.

| Symbol | Meaning | Where it comes from |
| --- | --- | --- |
| *t* | Observation time in UTC | The entered time, after conversion to UTC |
| *t*₀ | J2000.0 epoch | `2000-01-01 12:00` UTC |
| *d* | Days since *t*₀, including the fraction of a day | `elapsed.total_seconds() / 86400` |
| λ | Longitude, positive east | The number you type |
| φ | Latitude, positive north | The number you type |
| α | Right ascension | `ra_degrees` |
| δ | Declination | `declination_degrees` |
| θ | Local sidereal angle | Derived |
| *H* | Hour angle | θ − α |

### Days since J2000.0

The epoch is noon UTC on 1 January 2000, which is the J2000.0 origin used by this sidereal-time series (Julian Date 2451545.0).

```text
d = (t − t₀) / 86400
```

`86400` is the number of SI seconds in a mean solar day. The fraction of a day matters: four minutes of clock time is about one degree of sky.

### Greenwich and local sidereal time

A mean solar day is longer than a rotation relative to the stars, because the Earth also moves around the Sun. The stars therefore gain about 0.9856° per solar day, and the sidereal angle advances by about 360.98564736629° each day.

The script uses the linear part of the standard series for Greenwich mean sidereal time (the form in Jean Meeus, *Astronomical Algorithms*, and in the IAU expressions used by the U.S. Naval Observatory):

```text
GMST = (280.46061837 + 360.98564736629 · d)  mod 360
```

`280.46061837°` is the Greenwich sidereal angle at the epoch. The two smaller terms of that series (in the square and cube of Julian centuries) are left out. Near the present they change the angle by a small fraction of an arcsecond.

Local sidereal time is Greenwich sidereal time plus east longitude. In degrees, that is the **local sidereal angle**:

```text
θ = (280.46061837 + 360.98564736629 · d + λ)  mod 360
```

Dividing θ by 15 converts it to hours. The script computes that hour value and does not print it; altitude and azimuth use θ in degrees.

### Hour angle

```text
H = θ − α
```

*H* and α must be in the same unit. The script subtracts `ra_degrees` from θ, so the catalog entry has to carry right ascension in degrees. Sine and cosine are unchanged if *H* is left outside the range −180° to 180°, so the script does not wrap it.

### Direction in the local sky

Latitude rotates the equatorial axes into a horizon frame. The three components are the usual unit vector of the object: east, north, and up. They are the same relations as

```text
cos a · sin A = −cos δ · sin H
cos a · cos A =  sin δ · cos φ − cos δ · sin φ · cos H
sin a         =  sin δ · sin φ + cos δ · cos φ · cos H
```

with azimuth *A* starting at north and increasing toward the east. In the script those three lines are `east_component`, `north_component`, and `up_component`.

The east component carries a minus sign because a positive hour angle is westward: a star just past the meridian has a negative east component.

### Altitude and azimuth

```text
a = arcsin(up)
A = atan2(east, north)     then wrapped into [0, 360)
```

`atan2(east, north)` keeps the quadrant straight, including objects north of the zenith and objects in the west. Wrapping with `(A + 360) mod 360` makes west print as 270 rather than −90.

Together, `arcsin` of the up component is the altitude formula

```text
sin a = sin φ · sin δ + cos φ · cos δ · cos H
```

## Built-in catalog

The menu is fixed in `find_object_by_id`. Every entry stores right ascension in decimal hours (`ra_hours`) and in degrees (`ra_degrees`, equal to hours × 15), plus declination in degrees. The hour-angle line reads `ra_degrees`.

These are ICRS coordinates at epoch J2000 from [SIMBAD](https://simbad.u-strasbg.fr/). Sirius, Betelgeuse, Vega, and Polaris come from the Hipparcos reduction (van Leeuwen 2007). Proxima Centauri comes from Gaia.

| Option | Name | Right ascension | Declination |
| --- | --- | --- | --- |
| 1 | Sirius | 6.7524770222 h = 101.28715533° | −16.71611586° |
| 2 | Betelgeuse | 5.9195292667 h = 88.79293900° | +7.40706400° |
| 3 | Vega | 18.6156489861 h = 279.23473479° | +38.78368894° |
| 4 | Polaris | 2.5303040444 h = 37.95456067° | +89.26410897° |
| 5 | Proxima Centauri | 14.4952628148 h = 217.42894222° | −62.67949019° |

## Scope of the model

The numbers are a geometric alt-azimuth position for the coordinates stored in the catalog.

- The day count uses UTC as a stand-in for UT1. Leap seconds keep UT1 within 0.9 s of UTC, which is under 15″ of sidereal angle.
- Catalog positions are used as stored. There is no precession, nutation, or aberration from J2000 to the date you enter. Precession since 2000 is a few tenths of a degree and is the largest sky-position term left out for stars.
- Altitude is geometric. Atmospheric refraction is omitted; it lifts objects by roughly half a degree on the horizon and by about one arcminute at 45° altitude.
- Parallax is omitted. For these stars it shifts the position by less than an arcsecond.
- The observer’s height above the ellipsoid is omitted, so the horizon is the astronomical horizon through the observer, parallel to the geodetic horizon.

## License

Copyright (C) 2026 Germán Rocha.

This program is free software under the GNU General Public License, version 3 or any later version. See [LICENSE](LICENSE) and the SPDX header in `star-coordinates-calculator.py`.
