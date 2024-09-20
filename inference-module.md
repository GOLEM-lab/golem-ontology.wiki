# Inference Module

## Overview

The Inference Module models the provenance of any statement within the GOLEM framework, focusing on how inferences are made. It captures not just the statement but also the methods and sources used in the process. This module supports cases where the same source can be interpreted through different methods, potentially leading to varied conclusions. Similarly, the same statement can be inferred from multiple sources. By modelling these relationships, the Inference Module ensures transparency, providing a traceable path from source and method to final assertion and statements.

## Scope

The Inference Module models any GOLEM statement using the `crm:E13_Attribute_Assignment` class, which captures the attribution of properties to subjects. The subject of the statement is linked using P140 (assigned attribute to), and the object or value is linked using P141 (assigned). The module also includes the source and methods used to generate the statement. It also allows one E13 to serve as the source or premise for another.

## Ontology ([diagram](https://github.com/GOLEM-lab/golem-ontology/blob/main/inference_module/inference_ontology.png))

## Classes

- **`crm:E13_Attribute_Assignment`**: According to CIDOC CRM, this class represents the act of assigning a property to an object or asserting a relation between concepts (Bekiari et al., 2023). `crm:E13_Attribute_Assignment` allows for detailed modeling of attribution by specifying the subject and object of the attribution, capturing the type of property being attributed (`crm:E55_Type`), as well as linking statements to their sources and methods.

- **`crm:E55_Type`**: It represents the kind of property being assigned in the inference. It is the type of the assigned attributes in `crm:E13_Attribute_Assignment`.

## Properties

- **`crm:P140_assigned_attribute_to`**: This property links the `crm:E13_Attribute_Assignment` to the subject of the statement. 
- **`crm:P141_assigned`**: This property links the `crm:E13_Attribute_Assignment` to the object or value being assigned in the statement making process. 

- **`crm:P177_assigned_property_of_type`**: This property indicates the type of property or relationship being asserted in the attribution process. In [CRMsci](https://www.cidoc-crm.org/extensions/crmsci/html/CRMsci_v2.0.html#S9), the class `CRMsci:S9 Property Type` is a subclass of `crm:E55_Type`. In GOLEM, we can customize the property type to fit our needs, specifying categories like "topic," "character," or other relevant attributes depending on the context of the inference.

- **`crm:P16_used_specific_object`**: Links to the source used for both methods.
- **`crm:P32_used_general_technique`**: Links to the techniques applied for inference.

## Example 1: Topic Inference ([diagram](https://github.com/GOLEM-lab/golem-ontology/blob/main/inference_module/inference_topic_example.png))

In this example, we model the assignment of the topic "friendship" to the work *"Harry Potter and the Philosopher's Stone"* using two methods: **human reading** and **topic modelling**. Both methods lead to the same conclusion.

### Statement

- **Subject**: *Harry Potter and the Philosopher's Stone*
- **Object**: "Friendship"
- **Property Type**: "Topic"

### Methods
  1. **Human Reading**
  2. **Topic Modeling**

### Source
- **Source**: Text of *"Harry Potter and the Philosopher's Stone"*

### Inference Process

- **`crm:P140_assigned_attribute_to`**: Links the work to the `crm:E13_Attribute_Assignment`.
- **`crm:P141_assigned`**: Links the topic "friendship" to the `crm:E13_Attribute_Assignment`.
- **`crm:P177_assigned_property_of_type`**: Indicates the type of property (topic).
- **crm:P16_used_specific_object**: Links to the source (the text of "Harry Potter and the Philosopher's Stone").
- **crm:P32_used_general_technique**: Links to the techniques applied for inference (human reading or topic modelling). 