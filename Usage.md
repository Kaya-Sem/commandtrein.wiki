
Commandtrein supports the following actions:

## Timetable
Displays timetable / liveboard for a given station

```bash
commandtrein <station> # shows timetable for station
```

*Example:*
```bash
commandtrein Gent-Sint-Pieters
```
## Connections
Find connections between two stations


```bash
commandtrein <station1> to <name2>
```
*Example:*
```bash
commandtrein Gent-Sint-Pieters to Zingem
```

this command will display the avaible connections, including departure and arrival times, duration, and platform information.

## Search
List all SNCB stations
```bash
commandtrein search
```

To filter results, you will have to use tools like grep. Filtering is planned in upcoming releases
