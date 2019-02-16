This the initial stage of Socia development. On that stage we should construct a foundation for further development of the application, set up basic systems in deterministic, non-contradictory and extensible way for us to be able to iterate on it and apply new features seamlessly. This iteration has to support serialization from/to JSON and fulfil following requirements.

Institutions and objects will be missing for this stage and appear later in the course of development due to them being strongly tied to some advanced topics that need to be first implemented in other systems.

# Requirements for Iteration 0
_Environment requirements_:
1. Environment should have a heightmap that mimics (with acceptable level of inconsistency) real wold terrain height proportions.
2. Environment should have water on the lowest parts of the terrain. The baseline of the water may be proportional to height differences of the terrain or configured from the settings. All water is considered fresh (drinkable) on this iteration.
3. Environment should have some vegetation spread with density based on proximity to water.

_Subject requirements_:
1. Subjects should have characteristics(stats for short) that affect their behaviour and lifecycle. On this stage there should be two of them: Intelligence and Charisma.
2. Subjects should have a Health, Hunger and Thirst properties(props for short). Hunger and Thirst are restored when a subject eats and drinks.
3. Subjects should be able to move and search for resources in the way that is both relatively reasonable and random to some degree(it may incline to smart or random side based on Intelligence stat of the subject).
4. When subjects are close to each other, they should be able to ineract with each other(attack, ally, run, share resources) based on their stats. Charisma may make a subject give some resources to the subject with hight Charisma stat, subjects with high Intelligence may be resistent to high Charisma stat of other subject.