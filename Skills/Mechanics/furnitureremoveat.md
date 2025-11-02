## Description
Removes the furniture at the target location


## Attributes
| Attribute      | Aliases     | Description                                             | Default       |
|----------------|-------------|---------------------------------------------------------|---------------|
| doDrops        | drops, drop, d | If the Furniture should drops its Drops once removed | false         |
| onRemoveSkill  | onRemove, then | The Metaskill to execute against the removed furniture | <!--type:Metaskill--> |


## Examples
```yaml
  FurnitureSkills:
  - removefurnitureat{doDrops=true} @selflocation{xoffset=1} ~onInteract
```

## Aliases
- [x] removefurnitureat


<!--TAGS-->
<!--tag:Meta-Mechanic:Thenable-->