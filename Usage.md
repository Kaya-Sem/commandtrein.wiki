
Commandtrein supports the following actions:

## Timetable
Displays timetable / liveboard for a given station

```bash
commandtrein timetable <station> # shows timetable for station
```

*Example:*
```bash
commandtrein Gent-Sint-Pieters
```
## Connections
Find connections between two stations


```bash
commandtrein <station1> <station2>
```
*Example:*
```bash
commandtrein Gent-Sint-Pieters Zingem
```

this command will display the available connections, including departure and arrival times, duration, and platform information.

## Search
List all SNCB stations
```bash
commandtrein search
```
To filter results, you will have to use tools like grep. Filtering is planned in upcoming releases

## Shortcut
List all shortcuts
```bash
commandtrein shortcut list
```

Add a new shortcut
```bash
commandtrein shortcut add <name> <station1> <station2>
``` 



