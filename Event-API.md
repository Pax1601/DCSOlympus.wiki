# unitSelection

Trigger: When a unit or units are selected.

## Returned data

### Arguments

Argument | Name | Description
---|---|---
0 | data | Information on all units in the selection.  See _Data structure_.


### Data structure
Key | Type | Description
---|---|---
units | Array of [Unit](https://github.com/Pax1601/DCSOlympus/wiki/) | List of all selected units


## Sample Code
```
document.addEventListener( "unitSelection", ( data ) => {
    console.log( data.units );
});
```