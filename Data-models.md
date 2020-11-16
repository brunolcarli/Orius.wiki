
The main models is defined by a `member` document stored on Mongo database containing the attributes and values saved for a member. This document, as a dict is used to magically construct a duck typed `Player` object, which contains battle logic, such as calculate damage taken and checkout if the player is alive. The `Player` class has a composition relation with `Skill` class that constructs member skills, used internally on combat logics.

The class diagram below describes the relations of the models:

![Models](https://i.ibb.co/5KsYKZ8/Screenshot-2020-11-16-11-07-44.png)