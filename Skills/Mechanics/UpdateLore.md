## Description
Reparses the lore in your item config


## Attributes
| Attribute | Aliases   | Description                                                          | Default |
|-----------|-----------|----------------------------------------------------------------------|---------|
| equipslot | slot, s   | The [slot](/../../../MythicMobs/-/wikis/Skills/EquipSlot) to target  |         |


## Examples
```yaml
MyItem:
  Id: stick
  Display: 'Godly Stick'
  Lore:
    - 'This is a random number <random.0to5>'
  Skills:
    - updatelore{} ~onUse
```


## Aliases
- [x] regeneratelore