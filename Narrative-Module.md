# Narrative Module

## Overview

The **Narrative Module** is designed to model the structure of narratives by introducing key concepts such as **`gc:G6_Fabula`** and **`gc:G7_Syuzhet`**, which represent the sequence of events in a narrative. 

- **`gc:G6_Fabula`** refers to the events of a narrative in their chronological and causal order ([Abbott, 2019](https://www-archiv.fdm.uni-hamburg.de/lhn/node/27.html)). It represents the underlying structure of what happens in the story. The *fabula* can only be constructed by the reader by processing the events as they are presented by the *syuzhet*.
- **`gc:G7_Syuzhet`** (often translated as "plot") refers to how events are presented and organized in the narrative, reflecting the author's choices in structuring the story for a specific effect ([Kukkonen, 2019](https://www-archiv.fdm.uni-hamburg.de/lhn/node/115.html)).

Both **`gc:G6_Fabula`** and **`gc:G7_Syuzhet`** are sequences of events, modeled as subclasses of **`dlp:course`**, which is a concept that selects and sequences events. A course describes the flow of events and, in narratives, it links to characters and their roles. This module further introduces **`gc:G9_Narrative_Function`** and **`gc:G10_Narrative_Role`**, which are the targets of **`gc:G6_Fabula`** and **`gc:G7_Syuzhet`**.

- A **`gc:G8_Narrative_Unit`** can be any minimal or fundamental component of narrative structure. This class is primarily introduced to allow to paraphrase and generalize narrative events, and allow for the comparative study of plot. For example, **hylemes** are narrative units, statements that include a subject, predicate, and optional object, representing basic building blocks of narrative structure ([Zgoll et al., 2023](https://brill.com/edcollchap-oa/book/9789004539761/BP000012.xml); [Pannach, 2023](https://aclanthology.org/2023.law-1.2.pdf)).
- **`gc:G9_Narrative_Function`** refers to the functional roles that narrative units play within a story, such as:
  - **Proppian Functions**: Based on Vladimir Propp’s theory, these describe typical roles and actions that occur in traditional folk tales ([Propp, 1968](https://monoskop.org/images/f/f3/Propp_Vladimir_Morphology_of_the_Folktale_2nd_ed.pdf)).
  - **Motifs**: Recurring thematic elements across different narratives. For example, some of the entries of Thompson's [Motif-Index of Folk-Literature](https://en.wikipedia.org/wiki/Motif-Index_of_Folk-Literature).
  
- **`gc:G10_Narrative_Role`** refers to the roles that characters play within a story, such as narrator, hero, or villain. Examples include **dramatis personae** from Propp's theories and archetypes from *commedia dell’arte* ([Lea, 1962](https://archive.org/details/italianpopularco0002leak)).

Note: some literary and folklore theories proposed taxonomies that span across the three GOLEM classes **`gc:G8_Narrative_Unit`**, **`gc:G9_Narrative_Function`**, and **`gc:G10_Narrative_Role`**. For instance, 

Additionally, the module introduces **`gc:G11_Narrative_Stoff`**:
- **`gc:G11_Narrative_Stoff`** represents the fundamental material or themes that form the basis of a narrative ([Zgoll et al., 2023](https://brill.com/edcollchap-oa/book/9789004539761/BP000012.xml)). These materials can manifest across different stories and mediums, and their arrangement can vary across different narratives. The stoff could be further link to specific type such as Aarne–Thompson–Uther Index ([ATU Index](https://en.wikipedia.org/wiki/Aarne%E2%80%93Thompson%E2%80%93Uther_Index)).

## Scope

The **Narrative Module** models both **`gc:G6_Fabula`** (the chronological order of events) and **`gc:G7_Syuzhet`** (the order in which events are presented). It also includes concepts for narrative functions, roles, events, narrative stoff, and narrative units. The module aligns with the Propp Ontology ([Pannach et al., 2021](https://www.semantic-web-journal.net/content/lions-and-yakshis-ontology-based-narrative-structure-modelling-culturally-diverse-0)), capturing elements of Propp's narrative theory, as well as the hyleme theory for modeling narrative statements ([Pannach et al., 2024](https://ediss.uni-goettingen.de/handle/11858/15123)).

## Ontology ([diagram](https://github.com/GOLEM-lab/golem-ontology/blob/main/narrative_module/narrative_ontology.png))

### Classes

- **`gc:G5_Narrative_Event`**: Represents individual events within a narrative.
- **`gc:G6_Fabula`**: Represents the chronological sequence of events as they occur in the story.
- **`gc:G7_Syuzhet`**: Represents how events are structured and presented in the narrative.
- **`gc:G8_Narrative_Unit`**: The minimal building block of a narrative, such as a hyleme or a motif.
- **`gc:G9_Narrative_Function`**: Describes the functional roles that narrative units perform in a story.
- **`gc:G10_Narrative_Role`**: Describes the roles that characters play within the narrative.
- **`gc:G11_Narrative_Stoff`**: Refers to the fundamental material or themes that form the basis of a narrative.
- **`gc:G1_Character`**: Represents characters within the narrative.
- **`lrm:F1_Work`**: Represents the narrative or the idea behind the story.
- **`lrm:F2_Expression`**: Represents a specific expression or version of a work, such as text, movie, or other mediums.

### Properties

- **`dlp:sequences`**: Links **`gc:G6_Fabula`** or **`gc:G7_Syuzhet`** to the events they sequence.
- **`rdfs:member`** (rdf:_1, rdf:_2, rdf:_3, etc.): Orders narrative units in a specific sequence in **`gc:G6_Fabula`** or **`gc:G7_Syuzhet`**.
- **`dlp:atomic-part`**: Indicates that a narrative unit is an atomic part of a narrative (linked to **`lrm:F1_Work`**).
- **`dlp:d-uses`**: Links a narrative or a narrative unit to its structure (as a **`dlp:course`**), its function, or its role.
- **`dlp:modal-target`**: Links **`gc:G6_Fabula`** or **`gc:G7_Syuzhet`** to narrative functions or roles.
- **`dlp:plays`**: Links characters to the narrative roles they play in the narrative.
- **`crm:P130_shows_features_of`**: Links **`gc:G6_Fabula`** to its underlying narrative stoff.
- **`crm:P67_refers_to`**: Link **`gc:G8_Narrative_Unit`** to the events they refer to. 

## Example ([diagram](https://github.com/GOLEM-lab/golem-ontology/blob/main/narrative_module/narrative_example.png))

Consider the work **_Harry Potter and the Deathly Hallows_**, with the following text expression:

*"Harry heard the high voice shriek as he too yelled his best hope to the heavens, pointing Draco’s wand: “Avada Kedavra!” “Expelliarmus!” Harry saw Voldemort’s green jet meet his own spell, saw the Elder Wand fly high, dark against the sunrise, spinning across the enchanted ceiling like the head of Nagini, spinning through the air toward the master it would not kill, who had come to take full possession of it at last. And Harry, with the unerring skill of a Seeker, caught the wand in his free hand as Voldemort fell backward, arms splayed, the slit pupils of the scarlet eyes rolling upward. Tom Riddle hit the floor with a mundane finality. Voldemort was dead, killed by his own rebounding curse."*

### Event Extraction

Based on the sentence structure and the main verbs, we can extract several key events in **chronological order**:

1. Harry heard the high voice shriek as he too yelled his best hope to the heavens, pointing Draco’s wand: “Avada Kedavra! ” “Expelliarmus!” 
2. Harry saw Voldemort’s green jet meet his own spell, saw the Elder Wand fly high, dark against the sunrise, spinning across the enchanted ceiling like the head of Nagini, spinning through the air toward the master it would not kill, who had come to take full possession of it at last.
3. And Harry, with the unerring skill of a Seeker, caught the wand in his free hand as Voldemort fell backward, arms splayed, the slit pupils of the scarlet eyes rolling upward. 
4. Tom Riddle hit the floor with a mundane finality.
5. Voldemort was dead, killed by his own rebounding curse.

### Hylemes and Narrative Order

From these events, we can extract **eight hylemes** (narrative statements):

1. [Tom Riddle is Voldemort]
2. Voldemort casts the "Avada Kedavra" curse.
3. Harry casts "Expelliarmus".
4. The spells collide in midair.
5. The Elder Wand flies through air.
6. Harry catches the Elder Wand.
7. Voldemort's curse rebounds.
8. Voldemort falls backward and dies.

### Fabula and Syuzhet

In this example, the **fabula** (chronological order of events) and **syuzhet** (narrative presentation) differ. For example:

- **Implied hyleme**: "[Tom Riddle is Voldemort]" is the first in the **fabula** (implied throughout the story) but is revealed only at the end in the **syuzhet**.
- **Event Reordering**: In the **fabula**, "Voldemort falls backward and dies" happens **after** "Voldemort's curse rebounds," but in the **syuzhet**, these events are written in reverse order.

### Fabula, Narrative Stoff, and Representation

The **fabula** demonstrates the **narrative stoff** that can be summarized as:

- "Voldemort dies as his own curse rebounds."
- "The Elder Wand’s loyalty is revealed to be with Harry."

This narrative stoff could be manifested across various representations, including movies, fan fiction, and other adaptations. The underlying sequence of events can remain the same, but different mediums may present the narrative elements differently.

### Proppian Functions and Dramatis Personae

Two major **Proppian functions** are evident from some of the hylemes in the story:

1. **Struggle**: The battle between Harry and Voldemort, represented by the spell-casting sequence.
2. **Victory**: Harry’s triumph, as Voldemort dies from his rebounded curse.

The example also features two **dramatis personae**:

- **Hero**: Played by Harry, who wins the final battle.
- **Villain**: Played by Voldemort, who ultimately falls victim to his own curse.

## Advantages

This model offers an approach for representing and analyzing narratives. It is able to distinguish between the **`gc:G6_Fabula`** (chronological order of events) and **`gc:G7_Syuthet`** (narrative order), allowing for **comparative analysis** across different narratives. By modeling both structures separately, it enables researchers to analyze how the same sequence of events can be presented in multiple ways.

Moreover, the model’s use of **`gc:G11_Narrative-Stoff`** allows for the representation of fundamental narrative material that can be **interpreted and reinterpreted** across various expressions—such as books, films, or fan fiction—while preserving the core events. This flexibility makes it easier to track how a narrative stoff is adapted and reshaped.

The use of the **`gc:G8_Narrative_Unit`** is a descriptive counterpart to events. It is an **information object** that refers to, but is distinct from, the actual event it describes. This distinction allows for the separate representation of the inference process that connects the narrative structure (**`gc:G6_Fabula`** and **`gc:G7_Syuthet`**) with the events themselves. The [inference module](https://github.com/GOLEM-lab/golem-ontology/wiki/inference-module) can then model how conclusions are drawn based on narrative interpretation, without conflating the actual events with their representations. By separating the narrative structure from the events, the model can apply different properties, such as **`dlp:follows`** (see [event module](https://github.com/GOLEM-lab/golem-ontology/wiki/Event-module)), to express relationships between events independently from how those events are sequenced or structured narratively. This distinction allows for more nuanced inference to be applied to both the events and the narrative structure within the ontology, making it a powerful tool for analyzing narrative forms and content.

## References

Abbott, H. P. (2019). Narrativity. In P. Hühn et al. (Eds.), *The living handbook of narratology*. Hamburg University. 

Kukkonen, K. (2019). Plot. In P. Hühn et al. (Eds.), *The living handbook of narratology*. Hamburg University. 

Lea, K. M. (1962). *Italian popular comedy: A study in the commedia dell'arte, 1560–1620 with special reference to the English stage* (Vol. 1). Russell & Russell.

Pannach, F. (2023, July). “Orpheus came to his end by being struck by a thunderbolt”: Annotating events in mythological sequences. In *Proceedings of the 17th Linguistic Annotation Workshop (LAW-XVII)* (pp. 10-18).

Pannach, F. A. K. (2024). *Narrative echoes across time and space*.

Pannach, F., Sporleder, C., May, W., Krishnan, A., & Sewchurran, A. (2021). Of lions and Yakshis. *Semantic Web, 12*(2), 219-239.

Propp, V. (1968). *Morphology of the folktale*. University of Texas Press.

Zgoll, A., Cuperly, B., & Cöster-Gilbert, A. (2023). In search of Dumuzi: An introduction to holistic narratology. In *The shape of stories* (pp. 285-350). Brill.