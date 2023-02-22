# unitSelection

Trigger: When a unit or units is selected.

## Returned data

### Arguments

Argument | Name | Description
---|---|---
0 | data | Information on all units in the selection


## Sample Code
```
document.addEventListener( "unitSelection", ( data ) => {
    console.log( data.units );
});
```