# clearSelection

Trigger: When all selections have been "cleared"

## Returned data

None.

## Sample Code
```
document.addEventListener( "clearSelection", () => {
    //  Do something like un-highlight units
});
```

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
units | object literal | List of all selected units, the key is their object ID, the value is a [Unit](https://github.com/Pax1601/DCSOlympus/wiki/Object-Reference:-Unit).


## Sample Code
```
document.addEventListener( "unitSelection", ( data ) => {
    Object.keys( data.units ).forEach( id => {
        console.log( data.units[ id ] );
    });
});
```