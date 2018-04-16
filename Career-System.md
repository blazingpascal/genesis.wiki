# Summary
The Career system is a way of giving our characters a livelihood that touches all other aspects of their life. It offers them a choice of potential jobs, as well as a way of being promoted, fired, and retiring.

# Why Do We Need It?
The Career system adds more dimensionality to our characters by giving them more to live for than just personal relationships. It will introduce another way of progression for a person's life besides age and relationships. It is also provides ample opportunity for interconnectedness between the various aspects of a person's life, with their [personality traits](link) influencing career choice, their [roles](link) influencing their career trajectory and actions, and their career influencing their relationships and attraction.

#  How It Interacts With Code
Each person, of working age, will have the ability to find a job with their action points. The job that they choose is based on their personality and archetypical Career Role. Once they have secured a job, starting at an entry-level position, they have opportunity to progress and gain promotions, or do poorly and get fired. They will also have the ability to quit their job, retire, change careers, or become a stay-at-home-parent (or take maternity/paternity leave). All of these actions will happen based on other life events, such as relationship progression, having a child, or reaching a certain age, and they will also be influenced again by personality and Career Role. We will also adapt our attraction system to take into account people's careers as traits that others can be attracted to.

# Basic Code Structures
### CareerManager.java
This class contains all of the management for an individual person's career. Each person is given a Career instance at birth that will only be used once they are a working age.

- currentJob: the Job that this person currently holds
- previousJobs: an array of Jobs that this person has held in the past
- occupation: this person's chosen career path (i.e. Doctor, Journalist)

This class will also implement the management of actions that can be taken in the general career trajectory of the person.

 - chooseCareer: picks a career based on personality and history of jobs once a person has reached a working age
 - findJob: attempt to get a job in the current career path
 - retire: leaves a job and does not look for a new one
 - quitJob: quits current job, looks for new one in same career path
 - switchCareer: quits current job, looks for one in new career path
 - takeLeave: takes a leave of absence from the current job (parental leave, sabbatical, medical absence) and returns later in time

### AOccupation.java
This abstract class will have variants for each career path that determine a person's hiring/firing/job progression. Different occupations look for different personality factors, and some may be harder to progress through.

- interview: evaluate person to see if they get hired (based on personality, job history, random factor)
- progressJob: increases or decreases performance of the person within their Job based on the person's role and random/occupation-dependent factors

### Job.java
This class contains all of the information about a specific job a person has held in their life.

- name: the title of the job (e.g. occupation title - Doctor, Journalist - not the specific role at a specific level)
- level: int 0-9 that determines how far up the path of promotions the person has climbed. 0 is an entry-level position, 9 is CEO or equivalent
- performance: double 0-1 that determines this person's current amount of job performance. Increasing it to 1 merits a promotion, decreasing it to 0 results in a firing
- status: active, fired, quit, or onLeave. Useful since jobs will still be on the record of people who have left
- promote: increase the level if the performance hits 1
- fire: fire the person if the performance hits 0

# Metrics
People with high Openness will join the Journalism and Visual Art careers and be less likely to join the Medical and Law Enforcement careers.
People with high Extraversion will join the Journalism, Law Enforcement, and Teaching careers and avoid the Visual Art career.
People with high Conscientiousness will join the Medical and Teaching careers and be less likely to join the Visual Art career.
People with high Agreeableness will join the Medical and Teaching careers.
People with high Neuroticism are less likely to join the Teaching and Law Enforcement careers.

Workaholics will stay in their occupation longer, advance faster in their careers, and retire later
Slackers will stay in their occupation longer, get fired more often, and retire later
Job Security Seekers will stay in their occupation longer and retire later
Jack Of All Trades will advance faster in their careers
