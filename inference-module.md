# Inference Module

## Overview

This module is designed to model the provenance of any proposition or statement within the GOLEM framework. Specifically, it focuses on the inference-making process for any information, utilizing the [CRMinf](https://www.cidoc-crm.org/crminf/fm_releases) ontology.

## Scope

This module covers three key aspects of inference:
1. **Source for inference**: The origin or basis of the inference.
2. **Method of inference**: The logic or methodology applied to make the inference.
3. **Premise for inference**: Other statements or propositions that the inference is based on.

## Ontology ([diagram](https://github.com/GOLEM-lab/golem-ontology/blob/main/inference_module/inference_ontology.png))

In this module, any statement within the ontology (e.g., character has features, character involved in relationships) is considered as `crminf:I2_Belief`. The formal representation of this belief is encapsulated in `crminf:I4_Proposition_Set`, which can be:
- A single RDF triple (atomic proposition).
- Multiple triples, or an entire knowledge graph (composite proposition).

The core of these statements is based on the subject–predicate–object structure. We use RDF reification to treat an entire statement as the subject in the inference triple.

The belief is concluded from the inference process, represented by `crminf:I5_Inference_Making`. The source of this inference is `crm:E73_Information_Object`, which could be a text, metadata, or any other information.

The inference also includes the method of inference, represented by `crminf:I3_Inference_Logic`. This can be linked to `crm:E55_Type` to specify the method, such as manual annotation or machine learning, indicating how the information was extracted from the source to support the belief.

Additionally, the inference may rely on a premise, meaning it is based on other beliefs. The formalization of the belief used as a premise is `crminf:I4_Proposition_Set`, which could be another triple within GOLEM or an external statement. The same logic can be applied to add an inference-making process for this statement, demonstrating the scalability of this module.

## Classes

- **`crminf:I2_Belief`**: Represents any proposition within the ontology.
- **`crminf:I4_Proposition_Set`**: The formal representation of a belief.
- **`crminf:I5_Inference_Making`**: The process of making an inference for any proposition.
- **`crminf:I3_Inference_Logic`**: The methodology or logic used in the inference.
- **`crm:E73_Information_Object`**: The source of inference, which can be further specified using subclasses such as `lrm:F2_Expression` for text or `crm:E33_Linguistic_Object` for metadata.
- **`rdf:Statement`**: Each `crminf:I4_Proposition_Set` is also an `rdf:Statement`, allowing specification of the subject, predicate, and object using `rdf:subject`, `rdf:predicate`, and `rdf:object`.

## Properties

- **`crminf:J4_that`**: Links a belief to its formal representation.
- **`crminf:J2_concluded_that`**: Links a belief to the inference that concluded this belief.
- **`crminf:J3_applies`**: Links an inference process to its method.
- **`crminf:J1_used_as_premise`**: Links the belief used as a premise for another belief.
- **`crm:P16_used_specific_object`**: Links the source to the inference process.

## Example 1: Relationship Inference ([diagram](https://github.com/GOLEM-lab/golem-ontology/blob/main/inference_module/inference_relationship_example.png))

This example illustrates how relationships between characters are inferred based on events.

### Statement

Hermione Granger and Ron Weasley are involved in a romantic relationship.

- **Subject**: romantic_love (`dlp:relationship`)
- **Predicate**: `dlp:involves`
- **Object**: Hermione Granger and Ron Weasley (`gc:G1_Character`)

### Inference Process

The inference-making process for this relationship statement involves the following:

1. **Premise**: The relationship forms based events. In this case, the premise is the event statement: "Hermione Granger and Ron Weasley participated in a kissing event during the Battle of Hogwarts."
   
2. **Method**: This relationship was inferred based on ontology rules. Specifically, the formation of the relationship is inferred from events.

3. **Premise Belief**: The premise belief (the kissing event) requires another inference process. This secondary inference process uses a textual source as evidence for the kissing event, which is a paragraph in the work "Harry Potter and Deathly Hallows".

### Premise Belief Inference

- **Event Statement**: "Hermione Granger and Ron Weasley participated in a kissing event during the Battle of Hogwarts."
  - **Source**: The source for this event is a `crm:E73_Information_Object`, which could be a text or metadata describing the event.
  - **Inference Method**: This event is inferred through manual annotation of the text, which would be linked via `crminf:I3_Inference_Logic`.