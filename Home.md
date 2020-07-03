PBQ-PixelmonExpansion is an addon for PixelBuilt-Quests that adds Pixelmon-specific tasks that you can use in quests. They can be used just like the base PBQ quests, by adding them and their config to the quest file. The quests available, and their configs and IDs, are:

### Breeding (`pbq:breeding`)
Task for breeding a poke. The modes can be set to `any` or `exact`: if set to exact, it will check the pokemon spec for that option. This task supports specifying the spec of the poke and both parents of the bred poke. 
```
{
    amount=1
    eggCheckMode=EXACT
    eggPokemonSpec="Pikachu lvl:5"
    id=99
    parent1CheckMode=EXACT
    parent1PokemonSpec="Pikachu lvl:5"
    parent2CheckMode=ANY
    parent2PokemonSpec=Pikachu
}
```

### Catching (`pbq:catching`)
Task for catching a specific amount of pokes. If mode = "any", any pokemon will account for this, if it's specific then only pokes matching the spec will account.
```
{
    amount=1
    id=100
    # Checking mode: "any" poke or a "specific" poke
    mode=any
    pokemonSpec="Pikachu lvl:5"
}
```

### Chatting (`pbq:chatting`)
Task for chatting with an Pixelmon NPC. NPCs can be specified (by their name), or if mode = "any", talking with any NPC will complete the quest.
```
{
    id=101
    # Checking mode: "any" NPC or a "specific" named NPC
    mode=any
    npc=Test
}
```

### Defeat Trainer (`pbq:defeat_trainer`)
Task for defeating a specified amount of Trainer NPCs. If mode = "level", this task will only account for trainers with level higher or equals the specified. If mode = "any", any trainer will complete.
```
{
    amount=1
    id=102
    level=10
    # Checking mode: "any" trainer or trainers with a least "level" level
    mode=any
}
```

### Has Caught (`pbq:has_caught`)
Task that completes if the player has caught any pokemon of the specified species.
```
{
    count=1
    id=103
    species=Pikachu
}
```

### Has Seen (`pbq:has_seen`)
Task that completes if the player has seen an pokemon of the specified species.
```
{
    id=104
    species=Pikachu
}
```

### Pokemon Fishing (`pbq:pokemon_fishing`)
Task that completes when the player gets a Pokemon via fishing. If `mode` = `ANY`, then fishing any poke will increase the task, otherwise (`mode` = `EXACT`) the poke must match the `pokemonSpec`.
```
{
    amount=1
    id=107
    # Pokemon check mode: "any" poke or an "exact" poke (that mets the pokemon spec)
    mode=ANY
    pokemonSpec="Pikachu lvl:5"
}
```

### Pokemon Level (`pbq:pokemon_level`)
Task that completes if the player has the specified amount of pokemon of the desired species and/or the desired level **on their party**. This task has several customization options.
```
{
    id=105
    level=10
    # Level check mode: Pokemon has "min" level X, "exact" X level or an "max" of X level
    levelMode=MAX
    pokemonAmount=1
    # Pokemon check mode: Player has "min" X pokes or "max" X pokes with the desired level
    pokemonAmountMode=MIN
    species=Pikachu
    # Species check mode: Pokemon with an "exact" species or "any" species
    speciesMode=EXACT
}
```

### Total Pokemon (`pbq:total_pokemon`)
Task that completes if the player has caught at least `count` pokemon.
```
{
    count=10
    id=106
}
```