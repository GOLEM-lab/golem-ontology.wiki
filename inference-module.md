# Inference Module

## Overview
The **Inference Module** models the provenance of any statement within the **GOLEM framework**, focusing on how inferences are made. It captures not just the statement but also the **methods** and **sources** used in the process. This module supports cases where the same source can be interpreted through different methods, potentially leading to varied conclusions. Similarly, the same statement can be inferred from multiple sources. By modeling these relationships, the **Inference Module** ensures transparency, providing a traceable path from source and method to final assertions and statements.

## Scope
The **Inference Module** models any GOLEM statement using the `crm:E13_Attribute_Assignment` class, which captures the attribution of properties to subjects. The subject of the statement is linked using `crm:P140_assigned_attribute_to`, and the object or value is linked using `crm:P141_assigned`. The module also includes the **sources** and **methods** used to generate the statement. It also allows one `crm:E13_Attribute_Assignment` to serve as the source or premise for another.

## Ontology ([diagram](https://github.com/GOLEM-lab/golem-ontology/blob/main/inference_module/inference_ontology.png))

### Classes

- **`crm:E13_Attribute_Assignment`**: According to **CIDOC CRM**, this class represents the act of assigning a property to an object or asserting a relation between concepts (Bekiari et al., 2023). `crm:E13_Attribute_Assignment` allows for detailed modeling of attribution by specifying the **subject** and **object** of the attribution, capturing the type of property being attributed (`crm:E55_Type`), as well as linking statements to their **sources** and **methods**.
  
- **`crm:E55_Type`**: Represents the kind of property being assigned in the inference. It is the type of the assigned attributes in `crm:E13_Attribute_Assignment`.

### Properties

- **`crm:P140_assigned_attribute_to`**: Links the `crm:E13_Attribute_Assignment` to the **subject** of the statement.
  
- **`crm:P141_assigned`**: Links the `crm:E13_Attribute_Assignment` to the **object** or **value** being assigned in the statement-making process.

- **`crm:P177_assigned_property_of_type`**: Indicates the type of property or relationship being asserted in the attribution process. In [CRMsci](https://www.cidoc-crm.org/extensions/crmsci/html/CRMsci_v2.0.html#S9), the class `CRMsci:S9 Property Type` is a subclass of `crm:E55_Type`. In GOLEM, this property type can be customized to fit the context of the inference, specifying categories such as "topic," "character," or other relevant attributes.

- **`crm:P16_used_specific_object`**: Links to the **source** used for both methods.

- **`crm:P32_used_general_technique`**: Links to the **techniques** applied for inference.

---

## Example 1: Topic Inference ([diagram](https://github.com/GOLEM-lab/golem-ontology/blob/main/inference_module/inference_topic_example.png))

In this example, we model the assignment of the topic "friendship" to the work *Harry Potter and the Philosopher's Stone* using two methods: **human reading** and **topic modelling**. Both methods lead to the same conclusion.

### Statement

- **Subject**: *Harry Potter and the Philosopher's Stone*
- **Object**: "Friendship"
- **Property Type**: "Topic"

### Methods

1. **Human Reading**
2. **Topic Modelling**

### Source

- **Source**: The text of *Harry Potter and the Philosopher's Stone*

### Inference Process

- **`crm:P140_assigned_attribute_to`**: Links the work to the `crm:E13_Attribute_Assignment`.
- **`crm:P141_assigned`**: Links the topic "friendship" to the `crm:E13_Attribute_Assignment`.
- **`crm:P177_assigned_property_of_type`**: Indicates the type of property (topic).
- **`crm:P16_used_specific_object`**: Links to the **source** (the text of *Harry Potter and the Philosopher's Stone*).
- **`crm:P32_used_general_technique`**: Links to the **techniques** applied for inference (human reading or topic modelling).

## Example 2: Relationship Inference in *Harry Potter and the Deathly Hallows* ([diagram](https://github.com/GOLEM-lab/golem-ontology/blob/main/inference_module/inference_relationship_example.png))

In this example, we model the inference of a **romantic relationship** between Ron Weasley and Hermione Granger, based on an event described in *Harry Potter and the Deathly Hallows*. The relationship is inferred from the event: "Running at Ron, she [Hermione] flung them around his neck and kissed him full on the mouth."

### Sources

- **Source of event inference**: Text of *Harry Potter and the Deathly Hallows*
- **Source of relationship inference**: Event inference

### Inference Process

This example involves two layers of inferences, where the **relationship inference** (relationship assignment) uses the **event inference** (event assignment) as its premise:

#### 1. Event Assignment (Premise)

- **`crm:E13_Attribute_Assignment`**: Ron and Hermione are assigned as participants of the event (the kiss), with the text serving as the direct source.
- **`crm:P140_assigned_attribute_to`**: Links the attribute assignment to the **event**.
- **`crm:P141_assigned`**: Links the attribute assignment to **Ron** and **Hermione**.
- **`crm:P16_used_specific_object`**: The passage in *Harry Potter and the Deathly Hallows* is used as the source for the event assignment.

#### 2. Relationship Assignment (Based on Event Assignment)

- **`crm:E13_Attribute_Assignment`**: Infers the **romantic relationship** between Ron and Hermione, using the **event assignment** as its source.
- The **event assignment** (Hermione kissing Ron) serves as the **premise** that justifies the conclusion that a romantic relationship exists between the two characters.
- **`crm:P140_assigned_attribute_to`**: Links the attribute assignment to the relationship of **"Romantic Love"**.
- **`crm:P141_assigned`**: Links the attribute assignment to the **characters**.
- **`crm:P16_used_specific_object`**: The **event assignment** (Hermione kissing Ron) is used as the source for this **relationship assignment**, linking the two layers of inference.

## Advantages

By employing **`crm:E13_Attribute_Assignment`**, the module allows for the representation of attributions and argumentation without necessarily tying them to beliefs, which are mental states that raise issues concerning intersubjective access ([Sanfilippo et al., 2024](https://www.loa.istc.cnr.it/mite/wp-content/uploads/2024/09/MITE_D3_1.pdf)). The **`crm:E13_Attribute_Assignment`**, as described in the CIDOC CRM, models the action of making attributions, offering a more flexible, neutral representation of interpretational claims across various scholarly frameworks. 