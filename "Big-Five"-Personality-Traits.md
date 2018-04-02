# Summary
This would integrate the "big five" personality traits into the Person model. The "big five" personality traits are
* Openness to experience 
* Conscientiousness
* Extraversion
* Agreeableness
* Neuroticism

These traits would be used to inform career choices, relationship choices, and other goal-oriented choices.

# Why Do We Need It?
Right now our people only know how to befriend, romance, marry, and mate on the basis of physical traits and genetic heritage. This will add another dimension to that relationship calculation. Furthermore this will inform our soon to be implemented career system (link pending). Finally, this will likely affect how many action points an action takes per person.

# How It Interacts With Code
Each person would have a personality object that holds five values between 0 and 1 that correlate to the above traits. You can merge the two personalities to make a child personality similar to the role computation. When computing attraction, personality will be taken into account. This could be a simple greedy algorithm (looking for similarity) or be more complex. This can be used in the regard computation as well. 

# Basic Code Structures
## Enum
 * PersonalityTrait: Openness, Conscientiousness, Extraversion, Agreeableness, Neuroticism (Enum so that we can make more later)
## Classes & Interfaces
IPersonality - Interface
 * double getTraitValue(PersonalityTrait t) - gets a value between 0 and 1
 * IPersonality mergeWith(IPersonality other) - creates a child personality
 * IPersonality generatePersonality(Random r) - generates a random personality, used for founders

PersonalityImpl extends IPersonality
 * private double final openness, conscientiousness, extraversion, agreeableness, neuroticism (this could be a map instead)
 * Obviously implements IPersonality methods
## Methods in other places
### In GeneologyRules
 * Add consideration for personality into attraction/desire computation
 * Add consideration for personality into regard computation
### In Person-related classes and methods
 * Pass down a merged personality type.

# Tasks
 * Create code structures stated above as stated above
 * Discuss with others how this should mingle with careers, relationships, and action points
 * Add this to the output at the end

# Concerns
 * Is this extensible enough?
 * How difficult will it be work on things in parallel?

