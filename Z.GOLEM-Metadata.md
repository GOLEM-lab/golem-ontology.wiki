# GOLEM Metadata

## Metadata Categorization 

In our metadata model, we classify information based on two core categories:
- **`Work content`**
- **`Work idea`**

Work Content, represented as `lrm:F2_Expression`, which realizes the idea of an `lrm:F1_Work`, as illustrated in the diagram.

## Using Schema.org

We use `Schema.org` for most metadata elements due to its wide range of expressivity. By maintaining consistency in `Schema.org` usage, we ensure coherence across metadata descriptions. Additionally, `Schema.org` metadata can be easily aligned with other standards, such as `Dublin Core`, allowing for seamless interoperability.

## Metadata for `lrm:F1_Work`

An `lrm:F1_Work` is associated with various metadata elements, including:

- **Fandom (`G15_Fandom`)**: The work may be part of a fan community.
- **Collections and Series**: A work may belong to a collection or be part of a series.
- **Characters**: `F1_Work` links to characters.  
- **Genre**: `F1_Work` has genre. 

## Metadata for `lrm:F2_Expression`

**Dimension**: Any measurable aspect of the text, such as word count, kudos. 

These dimensions are linked to `crm:E54_Dimension`, which includes:

- **Type** (e.g., `word count`, `kudos count`)
- **Value** (the measurement)

**Author**: Represented by `crm:E39_Actor`. We are linking authorship to `lrm:F2_Expression` rather than `lrm:F1_Work` because there are cases of stories that are translated from other languages. In these cases, the author of the translation is different from the author of the original work.

**Publisher**: Represented by `lrm:F11_Corporate_Body`.

For simplicity, `Schema.org` can act as a shortcut in strict ontological representations (e.g., using `lrm:F3_Manifestation` linking to creator and publisher)

Other metadata describing textual information includes:

- **Rating**
- **Language**
- **Date of creation or publication**

We link keywords to `crm:E55_Type`, allowing for structured classification.

Here is the GOLEM metadata diagram:
![GOLEM metadata](https://github.com/GOLEM-lab/golem-ontology/blob/main/metadata.png)
