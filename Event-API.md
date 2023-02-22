# clearSelection

Trigger: When all selections have been "cleared" as a single action, perhaps such as "clicking off" a selection which, from a logic point of view, means you're guaranteeing everything will be unselected.

### Arguments

Argument | Name | Description
---|---|---
0 | data | Information on all units which were selected .  See _Data structure_.


### Data structure
Key | Type | Description
---|---|---
units | object literal | List of all selected units, the key is their object ID, the value is a [Unit](https://github.com/Pax1601/DCSOlympus/wiki/Object-Reference:-Unit).


## Sample Code
```
document.addEventListener( "clearSelection", ( data ) => {
    Object.keys( data.units ).forEach( id => {
        console.log( data.units[ id ] );
        //  Remove highlight classes etc.
    });
});
```

# unitDeselection

Trigger: When a unit or units are deselected.  This differs from clearSelection in that you have one or more units still selected after the deselection happens.  Maybe you selected 8 units using a box-select and then wanted to deselect one unit in the middle because it was easier than multi-selecting the outer units.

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
document.addEventListener( "unitDeselection", ( data ) => {
    Object.keys( data.units ).forEach( id => {
        console.log( data.units[ id ] );
        //  Remove highlight classes etc.
    });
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
        //  Add highlight classes etc.
    });
});
```