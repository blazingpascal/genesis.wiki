# Summary
The JSON system for genetic traits reads in the various values for every genetic trait that we assign to people at birth. It replaces the previous Subtype class system. Each new trait in the JSON file will be automatically assigned to each person at birth, passed on to each person's children, and factor into attraction for relationships.

This system uses an external jar - Google's [gson](https://github.com/google/gson) - located at `lib/gson-2.8.2.jar`. The input file for all of the traits is located at `resources/genetics/traits.json`

# Why Do We Need It?
This system allows us to simplify the process of adding additional traits. Instead of creating a new class for each additional trait, we can amend the JSON file with a new object that specifies the trait name, trait values, and index of the array that splits the dominant and recessive types.

#  How It Interacts With Code
Much of the previous code that dealt with genetic traits (i.e. assigning them, computing how they are passed to offspring) has been minorly adjusted from the previous implementation of traits to deal with the new structures. The new system interacts with other code primarily through the preexisting GeneticsMap class for computing ones own traits and through the preexisting Person classes to determine trait attraction.

# Basic Code Structures
### JSON
Each genetic trait in the JSON file is formatted as follows:
- `name`: String identifier for the trait's name (i.e. `"hair color"` or `"cleft chin"`
- `values`: Array of all potential variants on the trait that can appear in people. Make sure to list the traits in order from least to most recessive.
- `split`:  Int that signifies where the dominant/recessive split is within the array of values.

### JSONTraits.java
This class loads the traits from a specified json file and stores them as individual instances of the  `TraitData` class within a HashMap. Several static methods within this class make accessing individual traits and trait values a simple process.

### TraitData.java
This class stores an individual trait's options as an array of Strings as well as methods for accessing trait variant names and values.

### SingleTrait.java
This class stores a particular variation of a trait as it appears in a person. It includes an int representation of the maternal and paternal allele, as well as an int representation of the trait's expression as it appears physically on the person.

# Concerns
The core classes and format of the JSON may have to be adjusted if we decide to include trait options that do not follow the current genetic inheritance rules - for example, if we implement x-linked recessive inheritance for additional traits like color-blindness or hemophilia. 