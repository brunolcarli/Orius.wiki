## Main

The system architecture is pretty simple. It is a python script running along a MongoDB instance inside a docker container from `python alpine`.
The service makes use from **discord API** so it can be integrated as a service application, this is a standard for discord application development.

![orius container representation](https://i.ibb.co/xXWJHVB/orius-container.png)

In general terms a client sends a command through discord interface, which is read by the service from discord API. If necessary the service will request operations to the database, process the data and return the result to the client on discord interface:

![General system interaction](https://i.ibb.co/4pfBGBW/orius-general.png)

## Formulas

The main system role is based on leveling up based on message sent, gather skills and cause combat damage. These features all use a math basis that will be exposed on this section


### Leveling up

Anytime a member sends a message on a discord channel that the bot has permission to read, the bot will update the member adding a value to the message count attribute of the member on database.

To level up each member has an attribute named `next_lv` which defines a value to reach so the member can increment the `lv` by one. The next level defines the amount of messages the member has to sent on the discord server to level up, and its defined by the formula:

![f1]

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=nextLv=\left\lceil{\frac{2(lv^{2.6})}{2}}\right\rceil

The necessary amount of messages for leveling up based on the above formula is described below:

```
Lv: 1 Next Lv: 1
Lv: 2 Next Lv: 7
Lv: 3 Next Lv: 18
Lv: 4 Next Lv: 37
Lv: 5 Next Lv: 66
Lv: 6 Next Lv: 106
Lv: 7 Next Lv: 158
Lv: 8 Next Lv: 223
Lv: 9 Next Lv: 303
Lv: 10 Next Lv: 399
Lv: 11 Next Lv: 511
Lv: 12 Next Lv: 640
Lv: 13 Next Lv: 788
Lv: 14 Next Lv: 955
Lv: 15 Next Lv: 1143
Lv: 16 Next Lv: 1352
Lv: 17 Next Lv: 1582
Lv: 18 Next Lv: 1836
Lv: 19 Next Lv: 2113
Lv: 20 Next Lv: 2414
Lv: 21 Next Lv: 2741
Lv: 22 Next Lv: 3093
Lv: 23 Next Lv: 3472
Lv: 24 Next Lv: 3878
Lv: 25 Next Lv: 4312
Lv: 26 Next Lv: 4775
Lv: 27 Next Lv: 5267
Lv: 28 Next Lv: 5790
Lv: 29 Next Lv: 6343
Lv: 30 Next Lv: 6927
Lv: 31 Next Lv: 7543
Lv: 32 Next Lv: 8193
Lv: 33 Next Lv: 8875
Lv: 34 Next Lv: 9591
Lv: 35 Next Lv: 10342
Lv: 36 Next Lv: 11128
Lv: 37 Next Lv: 11949
Lv: 38 Next Lv: 12807
Lv: 39 Next Lv: 13702
Lv: 40 Next Lv: 14634
Lv: 41 Next Lv: 15605
Lv: 42 Next Lv: 16614
Lv: 43 Next Lv: 17662
Lv: 44 Next Lv: 18749
Lv: 45 Next Lv: 19878
Lv: 46 Next Lv: 21047
Lv: 47 Next Lv: 22257
Lv: 48 Next Lv: 23509
Lv: 49 Next Lv: 24804
Lv: 50 Next Lv: 26141
Lv: 51 Next Lv: 27523
Lv: 52 Next Lv: 28948
Lv: 53 Next Lv: 30418
Lv: 54 Next Lv: 31932
Lv: 55 Next Lv: 33493
Lv: 56 Next Lv: 35099
Lv: 57 Next Lv: 36752
Lv: 58 Next Lv: 38452
Lv: 59 Next Lv: 40199
Lv: 60 Next Lv: 41995
Lv: 61 Next Lv: 43839
Lv: 62 Next Lv: 45732
Lv: 63 Next Lv: 47675
Lv: 64 Next Lv: 49668
Lv: 65 Next Lv: 51711
Lv: 66 Next Lv: 53804
Lv: 67 Next Lv: 55950
Lv: 68 Next Lv: 58147
Lv: 69 Next Lv: 60396
Lv: 70 Next Lv: 62699
Lv: 71 Next Lv: 65054
Lv: 72 Next Lv: 67463
Lv: 73 Next Lv: 69927
Lv: 74 Next Lv: 72445
Lv: 75 Next Lv: 75017
Lv: 76 Next Lv: 77646
Lv: 77 Next Lv: 80330
Lv: 78 Next Lv: 83071
Lv: 79 Next Lv: 85868
Lv: 80 Next Lv: 88723
Lv: 81 Next Lv: 91635
Lv: 82 Next Lv: 94606
Lv: 83 Next Lv: 97635
Lv: 84 Next Lv: 100723
Lv: 85 Next Lv: 103870
Lv: 86 Next Lv: 107077
Lv: 87 Next Lv: 110345
Lv: 88 Next Lv: 113673
Lv: 89 Next Lv: 117062
Lv: 90 Next Lv: 120513
Lv: 91 Next Lv: 124025
Lv: 92 Next Lv: 127600
Lv: 93 Next Lv: 131237
Lv: 94 Next Lv: 134938
Lv: 95 Next Lv: 138702
Lv: 96 Next Lv: 142530
Lv: 97 Next Lv: 146423
Lv: 98 Next Lv: 150380
Lv: 99 Next Lv: 154402
Lv: 100 Next Lv: 158490
```

So this means that, to reach `lv` **50** is necessary to have send *26.141* messages on a server, assuming that the EXP Factor is setted to `1`.

## Base stats

All players starts with same base stats, which are:

| lv       | 1   |
|----------|-----|
| max_hp   | 200 |
| max_mp   | 100 |
| strength | 10  |
| defense  | 10  |
| magic    | 10  |

### Lv up attributes

Each time a member levels up, he/she grows randomly the attributes stats.

- `hp` grows randomly between `10` and `50`;
- `mp` grows a random number between `5` and `25`;
- `strength`, `defense` and `magic` grows randomly between `0` and `2`;

Each time member levels up, he/she earns `2` skill points to spend on any attribute he/she wants to.


## Skills

Skills are a special movement a member can do. The skill use is for battling purposes, or a player vs player (*pvp*) interaction.
When a member level up it has a chance of 50% of learning a skill.

Skills has a cost of **movement points** (`mp`) and the member has to spend `mp` to use it.
Also, skills has a **skill power** from weaker skills (20 ~ 40 `power`) to strong skill movements (80 ~ 100 `power`)

The skill gathering is always random, can you collect them all?

### Learning skills

Each time the member levels up, the member has 50% of learning a skill of his rank. The learning is random and if the computer choose a skill already learned, it will skip, so the more skills you have, the less chance of learning a new one.

The ranks are:

| lv      | rank     |
|---------|----------|
| 1 ~ 10  | basic    |
| 11 ~ 30 | champion |
| 31 ~ 50 | ultimate |
| 51+     | master   |


### Skill damage

The skill damage is calculated whenever a member uses a skill on another member. To calculate the damage the computer will use the skill power, and a variable attribute value that depends on skill type:

- if skill type is **physical**, will use attacker `strength` + skill power against defender `defense`;
- if skill type is **magic**, will use attacker `magic` + skill power against defender `magic`;

The sum of these attributes will then be divided by `2` then summed to twice the attacker `lv`, resulting in damage value. Eventually, due to the stats distance of a strong and a weak player could result in low damage, therefore, the minimum damage is `1`.

The general damage formula is defined by:


![damage equation](https://i.ibb.co/kyT2QvR/damage-formula.gif)

## File structure

The file structure is segmented in the `root`, the `orius/` folder and the `core/` folder.
The root has the main files which are responsible for running the service, such as the `Makefile`, `main.py` and *dockerfiles*.
The `orius/` folder contains settings and environment stuff, which are necessary for correct program execution.
The `core/` folder contains the main source code and logic algorithms.

Bot commands are defined in `core/commands.py`.

```
.
├── core
│   ├── character
│   │   ├── player.py
│   │   └── skill.py
│   ├── commands.py
│   ├── db_tools.py
│   └── util.py
├── docker-compose.yml
├── Dockerfile
├── main.py
├── Makefile
├── orius
│   ├── environment
│   │   ├── docker_template
│   │   └── template
│   ├── __init__.py
│   ├── requirements
│   │   ├── common.txt
│   │   └── development.txt
│   └── settings.py
└── README.md
```
