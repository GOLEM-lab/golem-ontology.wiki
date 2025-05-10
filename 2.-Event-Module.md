# Event Module

## Overview
The event module models the relationships between narrative events and their temporal relationships. This module provides a structured framework to analyze how events are interconnected within a narrative, focusing on both the mereological and temporal aspects of these relationships.

## Scope
The Event Module encompasses two main types of relationships ([Bartalesi et al., 2017](https://openportal.isti.cnr.it/data/2017/377875/2017_377875.postprint.pdf)):

1. **Mereological Relations**: These relate events to other events that include them as parts. 

2. **Temporal Occurrence Relations**: These associate each event with a time interval during which it occurs. An event occurs before (or during, or after) another event if the period of occurrence of the former event is before (or during, or after) that of the latter.

The module also includes:
- The specific time point at which an event occurs or its duration.
- The characters participating in the event and their psychological states.
- Special objects present in the event that may play a significant role in the narrative.

## Ontology ([diagram](https://github.com/GOLEM-lab/golem-ontology/blob/main/event_module/event_ontology.png))

### Classes

- **`gc:G5_Narrative_Event`**: Aligns with `dlp:perdurant`, focusing on active events such as processes or changes of state. It can encompass physical events or psychological events like recalling or thinking.
  
- **`crm:E55_Type`**: Defines event types, which include process events and changes of state.

- **`gc:G3_Psychological_State`**: Aligns with `dlp:state`, focusing on the temporally stable mental states of characters.

- **`gc:G1_Character`**: Represents characters participant in the narrative events.

- **`gc:G16_Object`**: Represents special objects present in certain events that may play significant roles in the narrative.

- **`dlp:time-interval`**: Includes both the duration and specific time points at which events occur.

### Properties
The module includes the following properties to establish relationships between events:

- `dlp:follows` (`precedes`): Indicates the sequential relationship between events.
  
- `dlp:temporally-included-in`: Represents inclusion of events within larger events.

- `dlp:temporally-overlaps`: Indicates that two events occur simultaneously or during the same time period.

- `dlp:duration-of`: Specifies the duration of an event.

- `dlp:temporal-location`: Links a perdurant to its time interval.

- `dlp:participant`: Identifies characters or objects participating in the event.

## Example ([diagram](https://github.com/GOLEM-lab/golem-ontology/blob/main/event_module/event_example.png))
In Harry Potter and the Goblet of Fire, the Yule Ball event occurs on Christmas Eve. This event includes (temporally-includes) several individual events:

1. Hermione arrives at the ball with Viktor Krum.
2. Ron argues with Hermione about her date.
3. Harry and Ron walk outside to escape the chaos.
4. Cedric gives Harry a hint about the egg.

These events can be organized in chronological order using the `follows` relationship. 

- Ron participates in the argument with Hermione and experiences a jealous psychological state when (temporally-overlaps) Hermione arrives with Viktor Krum.
- The event where Harry and Ron walk outside to escape the chaos represents a change of state (type), while the other events are categorized as process events.
- The egg is a special object present in the event where Cedric gives Harry a hint.

## Reference
Bartalesi, V., Meghini, C., & Metilli, D. (2017). A conceptualisation of narratives and its expression in the CRM. *International Journal of Metadata, Semantics and Ontologies*, 12(1), 35-46. https://doi.org/10.1504/IJMSO.2017.10005083
