## Description
Checks if the targeted Furniture entity has a specific direction


## Attributes
| Attribute      | Aliases     | Description                                                  | Default  |
|----------------|-------------|--------------------------------------------------------------|----------|
| direction      | dir, d      | The direction to check for                                   |          |

### Direction Attribute
Possible directions are
- `SOUTH`
- `SOUTH_WEST`
- `WEST`
- `NORTH_WEST`
- `NORTH`
- `NORTH_EAST`
- `EAST`
- `SOUTH_EAST`


## Example
```yaml
  Conditions:
  - furnitureDirection{d=NORTH} true
```