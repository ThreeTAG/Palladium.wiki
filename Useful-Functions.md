# Superpower Util

`superpowerUtil.setSuperpower(LivingEntity entity, ResourceLocation powerId)`  
Sets the entity's superpowers to just the given one

`superpowerUtil.setSuperpowerIds(LivingEntity entity, ResourceLocation... powerIds)`  
Sets the entity's superpowers to the given ones

`superpowerUtil.hasSuperpower(LivingEntity entity, ResourceLocation powerId)`  
Tests if the entity has the given superpower

`superpowerUtil.addSuperpower(LivingEntity entity, ResourceLocation powerId)`  
Adds a superpower to the entity

`superpowerUtil.removeSuperpower(LivingEntity entity, ResourceLocation powerId)`  
Removes a superpower to the entity

`superpowerUtil.removeAllSuperpowers(LivingEntity entity)`  
Removes all superpowers from an entity

# Ability Util
`getEntries(LivingEntity entity)`  
Returns all ability entries from the given entity

`getEntries(LivingEntity entity, ResourceLocation abilityId)`  
Returns all ability entries of the given ability type from the entity

`getEntry(LivingEntity entity, ResourceLocation powerId, String abilityKey)`  
Returns a specific ability entry from a specific power

`isUnlocked(LivingEntity entity, ResourceLocation powerId, String abilityKey)`  
Checks if a specific ability entry is unlocked

`isEnabled(LivingEntity entity, ResourceLocation powerId, String abilityKey)`  
Checks if a specific ability entry is enabled