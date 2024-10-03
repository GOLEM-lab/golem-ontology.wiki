# Setting Module

## Overview
The setting module models the narrative universe in which a story unfolds, encompassing the spatial, cultural, and social contexts that shape characters and events. The setting defines the situation and surroundings relevant to the narrative and can either be independent of or intertwined with events. Settings play a vital role in satisfying the narrative framework of a work, providing background where events occur and characters interact. A setting may change dynamically within a single work.

## Scope
This module includes settings that incorporate elements like time, location, characters, and events, though these elements are not necessarily part of the setting itself. A setting must satisfy the narrative structure of the work it belongs to. It can evolve or be replaced by new settings as the story progresses. Nevertheless, a setting is linked to the whole work, not to specific events, e.g. "the setting of “Eveline” [by J. Joyce] is early 20th-century lower-middle-class Dublin" ([Ryan, 2015](https://www-archiv.fdm.uni-hamburg.de/lhn/node/55.html#7)).

## Ontology ([diagram](https://github.com/GOLEM-lab/golem-ontology/blob/main/setting_module/setting_ontology.png))

### Classes

- **`gc:G12_Setting`**: Modelled as `dlp:situation`. A situation represents the narrative context of a work. According to DOLCE-Lite-Plus (2005), a situation arises because there is a description (e.g., a narrative) that "carves up" the setting into spatial, temporal, and social structures that satisfy the narrative. A setting is normally tied to the time and space of the entities in that setting. 

- **`gc:G13_Narrative_Location`**: Modelled as `dlp:non-physical-place`. Narrative locations are environments where events take place, but they are distinct from real-world locations. These locations are shaped by the narrative, representing imaginative or fictional spaces, even when they might be inspired by real-world places. A narrative location can be a part of a larger narrative space, and it serves as the spatial frame for characters and events.

- **`gc:G14_Object`**: Special objects that are present within the setting and may play a significant role in the unfolding narrative. Some objects may be typical for certain settings, e.g. magical object in fantasy settings.

- **`gc:G1_Character`**: Characters who appear in the setting.

- **`gc:G5_Narrative_Event`**: The events that occur within the narrative location. See [event module](https://github.com/GOLEM-lab/golem-ontology/wiki/Event-module/).

- **`dlp:time-interval`**: Represents the temporal dimension of the setting.

### Properties

- **`dlp:satisfies`**: Links the setting to the description it satisfies (i.e., the work it belongs to).

- **`dlp:setting-for`**: Connects the setting to the entities (time, locations, characters, events, objects) for which it provides a context.

- **`dlp:successor`**: Indicates that a setting may change or evolve over the course of a narrative, leading to a new or modified setting within the same work.

- **`dlp:proper-part`**: Establishes the relationship between broader and more specific narrative locations (e.g., smaller locations falling within larger narrative spaces).

- **`dlp:generically-dependent-on`**: Specifies when a narrative location is based on or derived from a real-world place.

- **`dlp:participant-place`**: Relates a narrative event to the location where it occurs.

- **`dlp:generic-location-of`**: Identifies the location of a character or object within a narrative setting.

- **`crm:P16_used_specific_object`**: In dynamic settings where the narrative location or context moves (such as travel or transitions), this property links vehicles that are actively used in the action. Also, in general, it indicates any objects used in an action.

- **`dlp:participant-in`**: Connects a character or object with the narrative events they take part in within the setting.

### Example ([diagram](https://github.com/GOLEM-lab/golem-ontology/blob/main/setting_module/setting_example.png))

#### Setting in *Harry Potter and the Goblet of Fire*

In *Harry Potter and the Goblet of Fire*, the **setting** of "Wizarding community rivalries during the Triwizard Tournament" includes specific **time intervals** and **points in time**, as well as **events** and **locations**. This setting satisfies the narrative work of *Harry Potter and the Goblet of Fire*, linking together the temporal and spatial elements that define the story.

- **Setting**:  
   - *Wizarding community rivalries during the Triwizard Tournament* is the general situation that provides the narrative framework for this part of the story.
   - **Satisfies**: The work *Harry Potter and the Goblet of Fire* (linked by `dlp:satisfies`).
   
- **Time intervals**:  
   - **From late autumn to the end of the school year** 
- **Locations**:  
   - **Quidditch World Cup campsite** (narrative location):
     - **Proper part of**: *Wizarding community during Triwizard Tournament* (linked by `dlp:proper-part`).
     - **Special object**: Quidditch banners and flags are featured objects that define the environment at the campsite (linked by `gc:G14_Object`).
     - **Event**: The *Quidditch World Cup match* is an event within this location (linked by `dlp:participant-place`).
   - **Forbidden Forest** (narrative location):
     - **Proper part of**: *Hogwarts School of Witchcraft and Wizardry* (linked by `dlp:proper-part`).
- **Events**:
   - **The Quidditch World Cup match**: An event happening at a specific point in time within the *Quidditch World Cup Campsite* location.
     - **Time**: A specific point in late summer, preceding the start of the school year.
- **Special Objects**:
   - **Quidditch banners and flags**: Featured in the *Quidditch World Cup campsite* location, providing important narrative symbolism for the rivalry between teams.

## References

Ryan, M.-L. (2019). Space. In P. Hühn et al. (Eds.), *The living handbook of narratology*. Hamburg University.
