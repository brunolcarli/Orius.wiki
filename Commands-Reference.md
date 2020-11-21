This page presents the Orius available commands.

## Quick index:

- [version](https://github.com/brunolcarli/Orius/wiki/Commands-Reference#version)
- [status](https://github.com/brunolcarli/Orius/wiki/Commands-Reference#status)
- [skills](https://github.com/brunolcarli/Orius/wiki/Commands-Reference#skills)
- [set_skill](https://github.com/brunolcarli/Orius/wiki/Commands-Reference#set_skill)
- [unset_skill](https://github.com/brunolcarli/Orius/wiki/Commands-Reference#unset_skill)
- [use_skill](https://github.com/brunolcarli/Orius/wiki/Commands-Reference#use_skill)
- [add_stat](https://github.com/brunolcarli/Orius/wiki/Commands-Reference#add_stat)
- [reset](https://github.com/brunolcarli/Orius/wiki/Commands-Reference#reset)


<hr />

### version

Returns the bot current version.

+ **Aliases**: [`v`]

+ **Params**: None

**Usage**:

```
o:version
```

<hr />

### status

Returns user general status.
The status shows general information about the current status of the user, such as `lv`, current and max `hp` and `mp`, attributes of `strength`, `magic`, `defense` and more.

+ **aliases**: [`st`]

+ **Params**: None

**Usage**:

```
o:status
```

<hr />

### skills

Lists all user learned skills.
If `set` param was specified the return the skillset, which contains the moves used for combat.

+ **Aliases**: [`sk`]

+ **Params**:
    - `list` (default): Returns a list of all learned skills;
    - `set`: Returns the user combat skillset;

**Usage**:

Listing learned skills:
```
o:skills
```

Listing skillset
```
o:skills set
```

<hr />

### set_skill

Set a learned skill for combat use. A skill in the skillset can be used for attacking other users. You can assign a learned skill with this command for combat use. You can only assign a learned skill, to check learned skills you have see the command `skills`.

+ **Aliases**: [`set_skill`|`ssk`|`assign`|`set`]

+ **Params**:
    - `skill_name`: Name of a learned skill

**Usage**:

```
o:set shock
```

<hr />

### unset_skill

Unset a skill from skillset. A skill in the skillset can be used for attacking other users.You cant unassign a skill if you have none or only one skill on the skillset.

+ **Aliases**: [`unset_skill`|`un`|`unassign`|`unset`]

+ **Params**:
    - `skill_name`: Name of a learned skill

**Usage**:

```
o:unset smash
```

<hr />

### use_skill

Uses a skill against a target member. A skill, in the most cases causes damage on target. You can only use a skill that is in your skillset.
You cant use skill on KOed player;
You cant use skill if youre KOed;
You cant use skill if you have not enough mp (move points) for using it.

+ **Aliases**: [`use_skill`|`use`|`cast`] 

+ **Params**:
    - `skill_name`: Name of the skill to use;
    - `target`: The target is a discord **mention**, which means you have to target someone by mentioning the member tag.

**Usage**:

Casts flame on BeelzeBruno
```
o:use flame @BeelzeBruno
```

<hr />

### add_stat

Increment an stat attribute by spending a skill point on it.
You must have skill points enough for the transaction.

+ **Aliases**: [`add_stat`|`add`|`addst`]

+ **Params**:
    - `attribute_name`: Must specify the stat attribute such as `hp`, `mp`, `defense` ...
    - `value`: The amount of skill points to spend on the attribute. Must be an integer number.

**Usage**:

Increase `magic` in `3`
```
o:add_stat magic 3
```

<hr />

### reset

Resets your character to initial stats condition.

The minimum `lv` required to reset is **50**.

Your `lv` will return to **1**. All stats will return to base stats.
All skills will be forgotten.
But, all skill points earned will be retain and the character will start again with that many skill points to redistribute anyway you like.

+ **Aliases**: [`rst`]

+ **Params**: None.

**Usage**:

```
o:reset
```
