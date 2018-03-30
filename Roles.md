# Summary
Roles are what turns the persons in our world into characters. They give them advantages and disadvantages in life and bring these characters together and tear them apart. Every person has one role that can be composed of other roles.
The types of roles could potentially include:
- The Combination Role (plannedish)
  - Holds all the roles
- The Romantic Role (implemented)
  - Defines how a person treats romance based on flirtation and monogamy* scores 
  - Archetypes include: Casanova, Soulmate Seeker, Celibate, Casual Dater
- The Career Role (plannedish) 
  - Defines how a person acts in the workplace based on tenacity and focus scores.
  - Archetypes could include: Workaholic, Slacker, Jack of All Trades, Average Employee 
- The Platonic Role (pitched)
  - Defines how a person treats platonic relationships based on depth and friendliness scores.
  - Archetypes could include: Friendly Neighbor, Close Circle Keeper, Friendly Enough, Frenemy Seeker, Common Enemy, Actually Hates Everyone
- The Narrative Role (pitched) based on goodness and importance scores.
  - Defines how important this person is to the narrative of Genesis. This would likely give special buffs or debuffs.
  - Archetypes could include: Hero, Villain, Hero's Sidekick, Villain's Mook, Distressed (Like Damsel in Distress but gender neutral), Background Character

*This should really be called monoamory but :woman_shrugging: 
# Why Do We Need It?
This is the stuff that makes persons into characters and adds more narrative into the world.

# How It Interacts With Code
Each Person will have a Role that affects all their choices they make, like relationship, career, and family choices. It will likely be used a lot in Geneology Rules.

# Basic Code Structures
Role class will contain an instance of each of the above roles
Classes will contain fields holding numerical scores as well as a title for the role. 
You can create a new role based on two parent roles like genetic traits. 
I would need to see how the career system and actin point system works.
Basically a list of "events" that roles can do that may be partial order planners

# Tasks
[] Create Role classes
[] Create merging class role behavior
[] Create partial order planners (which deserve their own design page)

# Concerns
This spiraling out of control and it overtaking the other work we've already done.