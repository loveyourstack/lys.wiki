This page shows the default URL parameters available when using the lys.Get and lyspg.Select functions to allow data selection from a store.

# Filtering

Filtering is done by specifying the column name, an operator and a value, for example: &name=Fruit

## Operators

The following operators are available:

| Name | Example |
| ------------- | ------------- |
| Equals | &name=Fruit |
| Not equals | &name=-Fruit |
| Starts with | &name=Fr~ |
| Ends with | &name=~uit |
| Contains | &name=\~rui~ |
| Not contains | &name=!\~rui~ |
| Empty | &name={empty} |
| Not empty | &name={!empty} |
| Null | &name={null} |
| Not null | &name={!null} |
| In | &name=Fruit|Veg |
| Not in | &name=!Fruit\|Veg |
| Contains any | &name=\~[uit\|eg]~ |
| Greater than | &price=>10 |
| Less than | &price=<10 |

# Paging

x

# Sorting

x

# Field selection