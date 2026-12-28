# Awesome Planetary Hours Resources

A curated collection of planetary hours calculators, traditional astrology references, calculation methods, and learning resources.

Planetary hours are a traditional timekeeping system in which the daylight and nighttime periods are each divided into twelve unequal hours. Each hour is associated with one of the seven classical planets according to the Chaldean order.

This directory brings together resources for anyone interested in understanding the system, calculating planetary hours, exploring its historical background, or using planetary time tables as part of traditional astrology studies.

This is an independently maintained reference collection. It does not promote planetary astrology as a scientifically established method of predicting events or outcomes.

## Contents

- [Planetary Hours Calculators](#planetary-hours-calculators)
- [Understanding Planetary Hours](#understanding-planetary-hours)
- [The Chaldean Order](#the-chaldean-order)
- [Planetary Days](#planetary-days)
- [How Planetary Hours Are Calculated](#how-planetary-hours-are-calculated)
- [Traditional Astrology References](#traditional-astrology-references)
- [Sunrise, Sunset & Location](#sunrise-sunset--location)
- [Common Questions](#common-questions)
- [Contributing](#contributing)

## Planetary Hours Calculators

Online calculators make it easier to explore planetary hours for a particular date and geographic location.

| Resource | Description | Type |
|---|---|---|
| [PlanetaryHours.org](https://planetaryhours.org/) | Online planetary hours calculator with location and date selection, daily planetary hour tables, and related learning resources. | Web |
| [Renaissance Astrology](https://www.renaissanceastrology.com/planetaryhoursarticle.html) | An educational reference explaining planetary days, planetary hours, the Chaldean order, and calculation methods. | Article |
| [Stellium](https://stellium.readthedocs.io/en/stable/_modules/stellium/electional/planetary_hours.html) | Python documentation and source code for calculating planetary hours in traditional electional astrology. | Python library |

When comparing calculators, check the selected location, date, sunrise and sunset definitions, and time zone settings. Different calculation conventions can produce slightly different results.

## Understanding Planetary Hours

Planetary hours are not the same as the standard sixty-minute hours used by civil clocks.

In the traditional system:

- The period from local sunrise to sunset is divided into twelve daytime hours.
- The period from sunset to the following sunrise is divided into twelve nighttime hours.
- Each segment is assigned one of the seven classical planetary rulers.
- The sequence follows the Chaldean order.
- The first planetary hour of the day is ruled by the planet associated with that weekday.

Because daylight and nighttime vary throughout the year, planetary hours are unequal in length.

For example, a location with longer summer daylight will generally have longer daytime planetary hours and shorter nighttime planetary hours than during winter.

The system is traditionally used in several branches of astrology, including electional astrology and historical astrological practice.

## The Chaldean Order

The Chaldean order is the sequence used to assign planetary rulers to successive planetary hours.

The seven classical planets are arranged as follows:

1. Saturn
2. Jupiter
3. Mars
4. Sun
5. Venus
6. Mercury
7. Moon

After the Moon, the sequence returns to Saturn and continues repeating.

This order is central to the planetary hours system. It determines which planet rules each successive hour after the first hour has been assigned to the ruler of the weekday.

For further reading, see [Planetary Hours and Days](https://www.renaissanceastrology.com/planetaryhoursarticle.html).

## Planetary Days

Each day of the traditional seven-day week is associated with one of the seven classical planets.

| Weekday | Planetary Ruler |
|---|---|
| Sunday | Sun |
| Monday | Moon |
| Tuesday | Mars |
| Wednesday | Mercury |
| Thursday | Jupiter |
| Friday | Venus |
| Saturday | Saturn |

The planetary day begins at local sunrise in this system, rather than at midnight.

The ruler of the weekday also rules its first planetary hour. The remaining hours follow the Chaldean sequence.

This relationship explains why the planetary hours cycle continues across the boundary between daytime and nighttime.

## How Planetary Hours Are Calculated

The calculation uses local sunrise and sunset times for a selected date, together with the sunrise time of the following day.

### Step 1: Find the local sunrise and sunset

For the selected location and date, obtain:

- Sunrise on the selected date.
- Sunset on the selected date.
- Sunrise on the following date.

### Step 2: Calculate the length of daylight

Subtract sunrise from sunset.

**Daylight duration = Sunset − Sunrise**

### Step 3: Divide daylight into twelve parts

Divide the daylight duration by twelve.

**Daytime planetary hour = Daylight duration ÷ 12**

### Step 4: Calculate the nighttime duration

Subtract sunset from the following sunrise.

**Night duration = Next sunrise − Sunset**

### Step 5: Divide nighttime into twelve parts

**Nighttime planetary hour = Night duration ÷ 12**

### Step 6: Assign planetary rulers

Begin with the planet associated with the weekday, then follow the Chaldean order continuously through all twenty-four hours.

The nighttime sequence continues from the final daytime hour. It does not restart with the weekday's ruling planet.

### Why Do Planetary Hours Change?

The duration of daylight and darkness changes with the seasons and geographic location.

As a result:

- Daytime planetary hours can be longer or shorter than sixty minutes.
- Nighttime planetary hours can have a different duration from daytime hours.
- The same planetary hour can begin at different clock times on different dates.
- Two locations can have different planetary hour schedules on the same date.

For a more detailed discussion, see [Calculating the Planetary Hours](https://libraryofagartha.com/Occultism/%27Aryan%27%20Occultism/Astrology/astrology%20books/Helena%20Avelar%20-%20On%20the%20Heavenly%20Spheres_A%20Treatise%20on%20Traditional%20Astrology.pdf).

## Traditional Astrology References

These resources provide additional context for studying the historical and traditional use of planetary hours.

| Resource | Description |
|---|---|
| [Planetary Hours and Days – Renaissance Astrology](https://www.renaissanceastrology.com/planetaryhoursarticle.html) | Discusses planetary rulers, the Chaldean sequence, calculation methods, and traditional applications. |
| [On the Heavenly Spheres](https://libraryofagartha.com/Occultism/%27Aryan%27%20Occultism/Astrology/astrology%20books/Helena%20Avelar%20-%20On%20the%20Heavenly%20Spheres_A%20Treatise%20on%20Traditional%20Astrology.pdf) | A traditional astrology reference that includes an explanation of planetary hour calculations. |
| [Chaucer's Treatise on the Astrolabe](https://middleagesforeducators.princeton.edu/sites/g/files/toruqf351/files/documents/Chaucer.pdf) | Historical material discussing the use of planetary hours and the astrolabe. |

When studying traditional sources, distinguish historical descriptions and astrological interpretations from modern astronomical calculations.

## Sunrise, Sunset & Location

Accurate local sunrise and sunset times are essential inputs for calculating planetary hours.

Useful considerations include:

- **Geographic coordinates:** Latitude and longitude affect local solar times.
- **Time zones:** The same solar event is displayed differently depending on the local time zone.
- **Daylight saving time:** Seasonal clock changes affect the local clock time shown.
- **Date selection:** The following day's sunrise is needed to calculate nighttime hours.
- **Solar definitions:** Different sunrise and sunset conventions can lead to small differences in calculated times.

For astronomical sunrise and sunset information, see the [NOAA Solar Calculator](https://gml.noaa.gov/grad/solcalc/).

A planetary hours table calculated for one city should not automatically be used for another city, even when the locations are in the same time zone.

## Common Questions

### Are planetary hours always sixty minutes long?

No. They are traditionally calculated by dividing daylight and nighttime into twelve equal portions each. Their duration changes with the length of daylight and darkness.

### Do planetary hours begin at midnight?

No. The traditional planetary day begins at local sunrise. This is different from the civil calendar day.

### Why are daytime and nighttime planetary hours different?

Daylight and nighttime are not always equal in length. Each is divided into twelve portions independently.

### Does the planetary sequence restart at sunset?

No. The Chaldean sequence continues from the last daytime planetary hour into the nighttime hours.

### Why do different calculators show different results?

Differences may come from sunrise and sunset definitions, geographic coordinates, time-zone handling, rounding, and calculation conventions.

### Are planetary hours an astronomical measurement?

The sunrise and sunset inputs are astronomical events. The assignment of planetary rulers and their traditional interpretations belong to an astrological timekeeping system.

## Contributing

Suggestions and corrections are welcome.

You can contribute by opening an issue or submitting a pull request.

Useful contributions include:

- Planetary hours calculators and applications.
- Traditional astrology references.
- Historical books and educational materials.
- Open-source planetary hours calculation libraries.
- Explanations of the Chaldean order.
- Planetary day and planetary hour reference tables.
- Corrections to calculation explanations or broken links.

### Submission Guidelines

To keep this directory reliable:

1. Prefer original sources and established educational references.
2. Clearly identify whether a resource is a calculator, article, book, library, or historical document.
3. Include author and publication information when available.
4. Avoid presenting traditional astrological interpretations as scientific findings.
5. Do not submit duplicate resources or promotional-only pages.
6. Check that links are publicly accessible and that their usage terms are respected.

## Related Resource

### [PlanetaryHours.org](https://planetaryhours.org/)

An online planetary hours calculator and learning resource.

You can use it to explore planetary hours for different dates and locations, review daytime and nighttime planetary rulers, and learn more about the traditional system.

The site is designed to make planetary hour schedules easier to explore without manually calculating each interval.

---

*This repository is an independent educational resource collection. It is not affiliated with any astrological organization or publisher. Historical and traditional astrological interpretations are presented for educational and cultural interest.*
