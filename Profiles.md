There are some scenarios where different mapping [configuration](https://github.com/leonardoporro/Detached-Mapper/wiki/Configuration) for the same pair of [DTO-Entity](https://github.com/leonardoporro/Detached-Mapper/wiki/Mapping-Graphs-(DTO-to-Entity)) may be useful.
For that, different profiles can be created. A profile is a mapping configuration associated with a key of any type. Then, when calling Map/MapAsync, the key is passed as an argument and the configuration for the given key it's used.

## Configuration




 
