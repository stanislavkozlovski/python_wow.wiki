Buffs currently only support static buffs, as in _Increase the player's health by 10 for 3 turns_.
The health stays increased for three turns and after said turns pass, it is removed from the player.

# How it loads information and what the class contains:
Using loader.py's load_buff function, we load a function from the database table `spell_buffs`, whose contents are the following:
entry,             name, duration,    stat,   amount,   stat2,   amount2,stat3,amount3, comment
    1,  Heart of a Lion,        5,strength,       10,        ,          ,     ,       , For the potion: Strength Potion
        stat - the stat this buff increases
        amount - the amount it increases the stat by
        duration - the amount of turns this buff lasts for
    This buff increases your strength by 10 for 5 turns.
We pair all three stat/amount columns into tuples and put them in a list. `[("strength", 10),(None, None),(None,None)]`

Using the class Buff from buffs.py, we create an instance of it to hold a specific buff. It's __init__ constructor accepts the following
`def __init__(self, name: str, buff_stats_and_amounts, duration: int):`
Where name is the name of the buff, buff_stats_and_amounts is a list of tuples, each holding information about the stat we are about to increase and the amount we are about to increase it by - `[("health", 5), ("mana", 5), ("strength", 10)]` and the duration is the amount of turns that it will last for.

Class Buff has a dictionary, which holds the amount each stat is increased by:
`# this dictionary will hold the meaningful information of what buff we give`
    `buff_amounts = {KEY_BUFF_TYPE_ARMOR: 0,`
                    `KEY_BUFF_TYPE_STRENGTH: 0,`
                    `KEY_BUFF_TYPE_HEALTH: 0,`
                    `KEY_BUFF_TYPE_MANA: 0}  # type: dict`

Said dictionary is filled from the `def _manage_buff_types(self, buff_list: list):` function which is called in __init__.



