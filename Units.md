# (Playable) Units options

## Randomize bases

Randomizes base (HP, Str, Mag, Skill, Spd, Luck) by any of these methods:

### By Variance

For each base stat: `New base stat ± variance`

Example:

**Leaf**, Delta = **3**

Base HP | Base Str | Base Mag | Base Skl | Base Spd | Base Luck | Base Def |
------- | -------- | -------- | -------- | -------- | --------- | -------- |
4 ± 3   | 0 ± 3    | 0 ± 3    | 0 ± 3    | 2 ± 3    | 6 ± 3     | 1 ± 3    |

Posible new bases:

Base HP   | Base Str | Base Mag | Base Skl  | Base Spd  | Base Luck | Base Def  |
--------- | -------- | -------- | --------- | --------- | --------- | --------- |
4 → **6** | 0        | 0        | 0 → **3** | 2 → **1** | 6 → **3** | 1 → **2** |

### By Redistribution

Adds up all base stat and redistributes, can add a variance to redistribution sum.

Example:

**Leaf**, variance = **0**

Base HP | Base Str | Base Mag | Base Skl | Base Spd | Base Luck | Base Def |
------- | -------- | -------- | -------- | -------- | --------- | -------- |
4       | 0        | 0        | 0        | 2        | 6         | 1        |

All bases = 4 + 0 + 0 + 0 + 2 + 6 + 1 = **13**

Possible new bases:

Base HP   | Base Str  | Base Mag  | Base Skl | Base Spd | Base Luck | Base Def  |
--------- | --------- | --------- | -------- | -------- | --------- | --------- |
4 → **1** | 0 → **5** | 0 → **2** | 0        | 2        | 6 → **0** | 1 → **3** |

## Randomize Growths

Randomizes (HP, Str, Mag, Skill, Spd, Luck) growths by any of these methods:

### By Variance

For each stat growth: `New stat growth ±variance`

Example:

**Finn**, Delta = **20**

HP Growth | Str Growth | Mag Growth | Skl Growth | Spd Growth | Luck Growth | Def Growth |
--------- | ---------- | ---------- | ---------- | ---------- | ----------- | ---------- |
60% ± 20% | 35% ± 20%  | 5% ± 20%   | 30% ± 20%  | 35% ± 20%  | 45% ± 20%   | 30% ± 20%  |

Possible new growths:

HP Growth     | Str Growth     | Mag Growth    | Skl Growth     | Spd Growth     | Luck Growth | Def Growth     |
------------- | -------------- | ------------- | -------------- | -------------- | ----------- | -------------- |
60% → **70%** | 35% → **50%**  | 5% → **0%**   | 30% → **10%**  | 35% → **45%**  | 45%         | 30% → **15%**  |

### By Redistribution

Adds up all stat growths and redistributes, can add variance to redistribution sum.

Example:

**Finn**, Variance = **30**

Amount to distribute = Growths Sum ± Variance

HP Growth | Str Growth | Mag Growth | Skl Growth | Spd Growth | Luck Growth | Def Growth |
--------- | ---------- | ---------- | ---------- | ---------- | ----------- | ---------- |
60%       | 35%        | 5%         | 30%        | 35%        | 45%         | 30%        |

Possible new growths:

Growths sum = 60 + 35 + 5 + 30 + 35 + 45 + 30 = **240**

Amount to distribute = 240 ± 30 = **210**

HP Growth | Str Growth    | Mag Growth   | Skl Growth    | Spd Growth    | Luck Growth   | Def Growth   |
--------- | ------------- | ------------ | ------------- | ------------- | ------------- | ------------ |
60%       | 35% → **40%** | 5% → **35%** | 30% → **10%** | 35% → **40%** | 45% → **20%** | 30% → **5%** |

### By Absolute

New growths will be between minimum value and maximum value.

Example:

**Finn**, Minimum growths: **5**, maximum growths = **90**

HP Growth | Str Growth    | Mag Growth   | Skl Growth    | Spd Growth    | Luck Growth   | Def Growth   |
--------- | ------------- | ------------ | ------------- | ------------- | ------------- | ------------ |
60%       | 35% → **40%** | 5% → **35%** | 30% → **10%** | 35% → **40%** | 45% → **20%** | 30% → **5%** |

## Randomize Classes

Randomizes playable character classes.

Unpromoted class changes to → Unpromoted class

Promoted class changes → Promoted class

Female characters get female classes.

**Exclude Healers** option excludes healers from class randomization.

**Exclude Thieves** option excludes thieves from class randomization.

## Movement stars

Randomizes units Movement stars. If **Exclude units with 0 stars** is selected only units who already have stars will be randomized.

## Leadership stars

Randomizes units Leadership stars.

If **Exclude units with 0 stars** is selected only units who already have stars will be randomized.

## Randomize skills

Randomizes skills, clears previous skills and adds between 0 and up to (selected amount).
