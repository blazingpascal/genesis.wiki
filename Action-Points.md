# Summary

The Action Point system defines how a Person pursues their goals. Put simply, each action possible has a point value:

* Romantic:
   * increasing the desire in a particular relationship -> 1pt
   * progressing a relationship type? -> 3pts
   * having a child -> 3pts (etc)
* Platonic:
   * making a new friend
   * increasing the regard in a particular relationship
* Career:
   * getting a job
   * getting a promotion
   * more actions TBD

Each action is associated with a lottery, or a method that gets called in the `incrementTime()` method in `AGenesis`. These action points can be spent with entries to the various lotteries -- adding something into the list of things the method in `incrementTime()` iterates over.

Each person gets a certain number of action points to spend per year. There are two steps to figuring out how a person spends them.
1. Divide up the points between the different areas, which correspond to the types of roles (Romantic, Platonic, and Career).
   * done in the Combination Role class, probably on creation (when the person is born)
2. Choose how to spend those divided action points within each of those areas.
   * done with the partial order planners of the each of the Role subtypes

# Why do we need it?
We use this to figure out a Person's priorities for the the year based on the type of person they are, and to make sure a Person can't "have it all" in one year.

# Basic Structures 
## Distributing Action Points Between Areas
* If the number of action points varies by Narrative Role, each Narrative Role has an action point value. Otherwise, a Combination Role has a static number of action points, the same for each person.
* A Combination Role will use that value to give each of its other sub roles (Romantic, Platonic, and Career) an action point value.
## Distributing Action Points Between Actions
* Each Role has a partial order planner, which, depending on the kind of role it is, the values inside that role, and a given state, returns an action. The Role has method getNextAction(), which returns the next action from its partial order planner.
* A Person has a method getGoals, which returns a Goals object.
* A Goals object has a bunch of methods that return its entries (or lack of them) to the various lotteries it can enter.
* A Person populates its Goals object with the output from its Role's getNextAction() method. The amount of time it calls that method, and which role subtypes it calls it on, are determined by the action points for each role.
## Spending Action Points
* In the `incrementYear()` method in `AGenesis`, we iterate through the living population, and use methods on each Person's Goals object to populate the pools for each of the methods we call later in the method (lotteries). 

# Tasks
* separate out some of the platonic vs romantic relationship stuff so it can be called separately 
* create the partial order planner interface? possibly using a library such as [this one](http://www.philippe-fournier-viger.com/plplan/plplan_example1.php)
* create each of the partial order planners for each role (Romantic, Platonic, and Career)
* create the Goals class, and figure out exactly how to populate it with whatever nextAction() gets returned
* refactor the methods in called in `incrementTime()` in `AGenesis` to iterate over specific pools of people, rather than the whole living population

# Stuff to think about, maybe for later

Should action points be spent when trying to complete an action by entering something into a lottery, or only when that action actually gets completed?

A few ideas as to how Narrative Role fits into all this:
* Give people action points based on their role. For instance, Heroes and Villains get more action points than Sidekicks and Mooks, who get more than the Distressed, who get more than the Background Characters.
* Have a base probability that a person will succeed at what they try at based on their role. For instance, the Distressed are less likely to succeed at what they try to do.
* a combination of the above

# Metrics
With action points, people’s actions should depend on their roles. 

Romantic goals: 
* People with higher monogamy values should be more likely to have a significant other, or a high desire with one other person
* People with higher flirtation values should be more likely to have medium desire with a lot of different people

Friendship goals:
* People with higher friendliness values should be more likely to have more relationships with positive regard values
* People with higher depth values should be more likely to have a few friends with extremely high regard values

Without action points, people’s actions shouldn’t differ too much, but should be logical.
* People should only get into romantic relationships with people who were previously their friends 
* People should be more likely to get married if they have a regard and desire values
