# Character Module

## Overview

This module is designed to model characters in fiction. We create the class `gc:G1_Character` for characters, as a subclass of `crm:E89_Propositional_Object` and `dlp:agentive-social-object`. A character is a participant in a storyworld, distinct from real-world persons ([Jannidis, 2019](https://www-archiv.fdm.uni-hamburg.de/lhn/node/41.html)). We could align characters with the class `crm:E89_Propositional_Object`, which comprises immaterial items that serve as topics of discourse and represent propositions about real or imaginary entities. Additionally, characters possess mental states such as intentions and beliefs, allowing them to engage in meaningful actions. Thus, we can align character to `dlp:agentive-social-object`. 

The concept of **Character-Stoff** is derived from the German term **Erzählstoff**, referring to narrative material, which represents the totality of different existing and potential materials for narrative variations, regardless of the medium (e.g., text, visual form, etc.) ([Zgoll et al, 2020](https://library.oapen.org/bitstream/handle/20.500.12657/23223/1/1006931.pdf#page=30)). **Character-Stoff** encompasses the complete range of representations and interpretations of a character, including their features, actions, relationships, and roles across all possible narratives and fictions.

We noticed that CIDOC CRM does not have a class for features that are not physical (`crm:E26_Physical_Feature`). Also, there is only `crm:E54_Dimension` for quantifiable features. Thus, for we create class `gc:G2_Feature`, which has subclasses `gc:G17_Character_Feature` and `gc:G18_Textual_Feature`. `gc:G2_Feature` is the qualitative attributes for various narrative elements, such as character. `gc:G17_Character_Feature`can include:
- **Biographical features**: e.g., birth, death
- **Physical features**: e.g., hair color, scar
- **Psychological features**: e.g., personality

## Scope

This module includes:
- Original and fanfiction characters
- Character-Stoff and character traits
- The works in which characters appear

For relationships between characters, see the [relationship module](https://github.com/GOLEM-lab/golem-ontology/tree/main/relationship_module). For events involving characters, see the [event module](https://github.com/GOLEM-lab/golem-ontology/tree/main/event_module).

## Ontology ([diagram](https://github.com/GOLEM-lab/golem-ontology/blob/main/character_module/character_ontology.png))

### Classes
- **`gc:G1_Character`**: Represents characters in fiction.
- **`gc:G0_Character-Stoff`**: Represents character material.
- **`lrm:F1_Work`**: Represents works of fiction.
- **`gc:G17_Character_Feature`**: Represents character features.
- **`crm:E55_Type`**: Represents types of characters (e.g., original or fanfiction) and types of works (e.g., original or fanfiction).

### Properties
- **`crm:P130_shows_features_of`**: Links a character to its Character-Stoff.
- **`gc:GP0_has_feature (GP0i_is_feature_of)`**: Links a character to its features.
- **`gc:GP1_is_character_in (GP1i_has_Character)`**: Links a character to the work they appear in.
- **`crm:P2_has_type`**: Links a character and a work to their type.
- **`dlp:successor`**: Links works in the same series.

## Example ([diagram](https://github.com/GOLEM-lab/golem-ontology/blob/main/character_module/character_example.png))

Consider the character **Harry Potter**. This character can appear in multiple works, both original and fanfiction. For example:

- **Original work**: "Harry Potter and the Philosopher's Stone" and "Harry Potter and the Chamber of Secrets".
- **Fanfiction work**: "All We Need is Hope"([link](https://archiveofourown.org/works/50409514)).

All instances of Harry Potter in these works are variations of the **Harry Potter Stoff**. Each manifestation of Harry Potter is linked to its corresponding work, and both the character and the work can be classified with types such as "original" or "fanfiction" to distinguish between them.

Additionally, "Harry Potter and the Philosopher's Stone" and "Harry Potter and the Chamber of Secrets" are part of the same series. By using ontology reasoning, we can infer that the Harry Potter character in "Philosopher's Stone" is a logical successor of the character in "Chamber" because the works are logically successive within the series.

Furthermore, all these variations of Harry Potter share the character feature of **bravery**.

## Reflection 

This module addresses the connection between characters and their derived forms, their appearances in various works, and their inherent features. By employing the concept of **Character-Stoff**, we unify all variants of the same character under a cohesive framework. Properties such as `crm:P130_shows_features_of` enable us to link different variants of a character, avoiding the need to link each variant individually.

## References

Jannidis, F. (2019). Character. In P. Hühn et al. (Eds.), *The living handbook of narratology*. Hamburg University.

Zgoll, C. (2020). Myths as polymorphous and polystratic Erzählstoffe. In *Mythische Sphärenwechsel: Methodisch neue Zugänge zu antiken Mythen in Orient und Okzident* (pp. 9-82).
