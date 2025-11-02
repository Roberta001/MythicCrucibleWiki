## Description
Sets an NBT value on an item


## Attributes
| Attribute | Aliases   | Description                                                          | Default |
|-----------|-----------|----------------------------------------------------------------------|---------|
| equipslot | slot, s   | The [slot] where the equipment you want to set the NBT of is located |         | 
| key       | k         | The NBT key to set. Can be a path                                    |         |
| value     | val, v    | The value to set                                                     |         |


## Examples
```yaml
  Skills:
  - setItemNBT{key=some_key;value=<caster.name>} @self
```
```yaml
  Skills:
  - setItemNBT{slot=HEAD;key=some_key;value=int/5} @self
```
```yaml
  Skills:
  - setItemNBT{key=some.other_key;value=double/5} @self
```


## Aliases
- [x] setSlotNBT