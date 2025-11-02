## Description
Consumes durability from the item that triggered the skilltree


## Attributes
| Attribute | Aliases   | Description                                                          | Default |
|-----------|-----------|----------------------------------------------------------------------|---------|
| amount    | a         | Amount to consume                                                    | 1       |
| breakitem | b, break  | Whether the item can break because of this mechanic                  | true    |
| breaksound | s        | The sound to emit if the item were to break             | entity.item.break<!--type:Sound-->|
| breakvolume | v       | The volume of the break sound                                        | 1.0     |
| breakpitch | p        | The pitch of the break sound                                         | 1.0     |


## Examples
```yaml
  Skills:
  - consumeuseddurability{a=10} @self ~onDamaged ?damagetag{tag=BLUNT}
```