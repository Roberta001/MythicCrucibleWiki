## Description
Checks if the target furniture is of the specified type


## Attributes
| Attribute | Aliases   | Description                                                          | Default |
|-----------|-----------|----------------------------------------------------------------------|---------|
| type      | t         | The type to check for                                                |<!--type:Furniture-->|


## Examples
```yaml
  TargetConditions:
  - furnitureType{t=ExampleFurniture} true
```