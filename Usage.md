
Commandtrein supports the following actions:

#### Display timetable / liveboard for a station

```bash
commandtrein <station> # shows timetable for station
```

*Example:*
```bash
commandtrein Gent-Sint-Pieters
```
#### Find connections between two stations
```bash
commandtrein <station1> to <name2>
```
*Example:*
```bash
commandtrein Gent-Sint-Pieters to Zingem
```

this command will display the avaible connections, including departure and arrival times, duration, and platform information.


#### List all SNCB stations
```bash
commandtrein search
```

To filter results, you will have to use tools like grep. Filtering is planned in upcoming releases
