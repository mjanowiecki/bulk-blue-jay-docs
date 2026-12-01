---
title: How to fill out person template CSV
hide:
  - toc
---
# How to fill out person template CSV

For template, go to link and then click "Download raw file" on right upper corner.
![Download raw file](../img/raw-file.png){ align=left }
<br>

:material-file-document: [Download blank template](https://github.com/mjanowiecki/archivesspace-collection-ingest/blob/main/csv-templates/blank-templates/person-template-blank.csv)

:material-file-document-check-outline: [Download example template](https://github.com/mjanowiecki/archivesspace-collection-ingest/blob/main/csv-templates/example-templates/person-template-example.csv)

## :octicons-light-bulb-16: Example of completed `person.csv`

| publish_person | authority_id                    | source | rules | name_order | prefix | title | primary_name | rest_of_name | suffix | fuller_form    | number | sort_name                         | dates     | dates_of_existence                                                                  | notes                                                                                                                                                                                                                        |
|----------------|---------------------------------|--------|-------|------------|--------|-------|--------------|--------------|--------|----------------|--------|-----------------------------------|-----------|-------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| TRUE           | http://viaf.org/viaf/example001 | viaf   | rda   | inverted   |        | Sir   | Azul         | Jay          | Jr.    |                | II     | Azul, Sir Jay Jr. II              |           |                                                                                     | note_type==bioghist;;label==Blue Jay Project;;publish_note==TRUE;;subnote_type==text;;content==Sir Jay Azul Jr. II was born in Portland, Maine. He worked on ornithology projects at seven universities throughout his career.;;publish_subnote==TRUE |
| TRUE           |                                 | local  | rda   | inverted   |        |       | Bleue        | K.C.         |        | Krista Clara |        | Bleue, K.C. (Krista Clara), 1973- | 1973-     |                                                                                     |                                                                                                                                                                                                                              |
| TRUE           | http://viaf.org/viaf/example002 | viaf   | rda   | inverted   | Mx.    |       | Hayashi      | Asuka        |        |                |        | Hayashi, Mx. Asuka, 1945-2007     | 1945-2007 | date_type_structured==range;;begin_date_expression==1945;;end_date_expression==2007 |                                                                                                                                                                                                                              |

## :material-table-heart: CSV columns

### Columns specific to workflow

??? note "sort_name"
    - While this is automatically generated during ingest, it is important to have it in the spreadsheet for matching with pre-existing names in step 4.
    - Required in CSV: :white_check_mark: True
    - Allows multiple values: :x: False 
    - Data type: [String](../workflow/2-fill-out-templates.md/#string)

### Columns related to `Basic Information`

??? note "publish_person"
    - ArchivesSpace field equivalent: Publish
    - Required in CSV: :white_check_mark: True
    - Allows multiple values: :x: False 
    - Data type: [Boolean](../workflow/2-fill-out-templates.md/#boolean)

### Columns related to `Identity Information: Name Forms`

??? note "authority_id"
    - ArchivesSpace field equivalent: Authority ID   
    - Required in CSV: :x: False
    - Allows multiple values: :x: False 
    - Data type: [String](../workflow/2-fill-out-templates.md/#string) - External URI

??? note "source"
    - ArchivesSpace field equivalent:  
    - Required in CSV: :x: False
    - Allows multiple values: :x: False 
    - Data type: [Controlled list](../workflow/2-fill-out-templates.md/#controlled-list) - Name Source 

??? note "rules"
    - ArchivesSpace field equivalent: Rules  
    - Required in CSV: :x: False
    - Allows multiple values: :x: False 
    - Data type: [Controlled list](../workflow/2-fill-out-templates.md/#controlled-list) - Name Rule

??? note "name_order"
    - ArchivesSpace field equivalent: Name Order 
    - Required in CSV: :white_check_mark: True
    - Allows multiple values: :x: False 
    - Data type: [Controlled list](../workflow/2-fill-out-templates.md/#controlled-list) - Name Person Name Order

??? note "prefix"
    - ArchivesSpace field equivalent: Prefix
    - Required in CSV: :x: False 
    - Allows multiple values: :x: False 
    - Data type: [String](../workflow/2-fill-out-templates.md/#string)

??? note "title"
    - ArchivesSpace field equivalent: Title
    - Required in CSV: :x: False 
    - Allows multiple values: :x: False 
    - Data type: [String](../workflow/2-fill-out-templates.md/#string)

??? note "primary_name"
    - ArchivesSpace field equivalent: Primary Part of Name
    - Required in CSV: :white_check_mark: True
    - Allows multiple values: :x: False 
    - Data type: [String](../workflow/2-fill-out-templates.md/#string)

??? note "rest_of_name"
    - ArchivesSpace field equivalent: Rest of Name
    - Required in CSV: :x: False
    - Allows multiple values: :x: False 
    - Data type: [String](../workflow/2-fill-out-templates.md/#string)

??? note "suffix"
    - ArchivesSpace field equivalent: Suffix
    - Required in CSV: :x: False
    - Allows multiple values: :x: False 
    - Data type: [String](../workflow/2-fill-out-templates.md/#string)

??? note "fuller_form"
    - ArchivesSpace field equivalent: Fuller Form
    - Required in CSV: :x: False
    - Allows multiple values: :x: False 
    - Data type: [String](../workflow/2-fill-out-templates.md/#string)

??? note "number"
    - ArchivesSpace field equivalent: Number
    - Required in CSV: :x: False
    - Allows multiple values: :x: False 
    - Data type: [String](../workflow/2-fill-out-templates.md/#string)

??? note "dates"
    - ArchivesSpace field equivalent: Dates
    - Required in CSV: :x: False
    - Allows multiple values: :x: False 
    - Data type: [String](../workflow/2-fill-out-templates.md/#string)

### Columns related to `Description Information: Dates of Existence`
??? note "dates_of_existence"
    - ArchivesSpace field equivalent: Dates of Existence section
    - Required in CSV: :x: False
    - Allows multiple values: :white_check_mark: True
    - Data type: [Subfield type](../workflow/2-fill-out-templates.md/#subfield-type)
    - Allowed subfields: 
        - date_type_structured
            - ArchivesSpace field equivalent: Date Type
            - Required in field: :white_check_mark: True
            - Data type: [Controlled list](../workflow/2-fill-out-templates.md/#controlled-list) - Date Type Structured
        - date_certainty
            - ArchivesSpace field equivalent: Certainty
            - Required in field: :x: False
            - Data type: [Controlled list](../workflow/2-fill-out-templates.md/#controlled-list) - Date Certainty
        - date_role
            - ArchivesSpace field equivalent: Single Date - Date Role
            - Required in field: :white_check_mark: True
            - Data type: [Controlled list](../workflow/2-fill-out-templates.md/#controlled-list) - Date Role
        - date_expression
            - ArchivesSpace field equivalent: Single Date - Date Expression
            - Required in field: :x: False
            - Data type: [String](../workflow/2-fill-out-templates.md/#string)
        - date_standardized
            - ArchivesSpace field equivalent: Single Date - Standardized Date
            - Required in field: :x: False
            - Data type: [String](../workflow/2-fill-out-templates.md/#string) - YYYY-MM-DD
        - date_standardization_type
            - ArchivesSpace field equivalent: Single Date - Standardized Date Type
            - Required in field: :x: False
            - Data type: [Controlled list](../workflow/2-fill-out-templates.md/#controlled-list) - Date Standardization Type
        - begin_date_expression
            - ArchivesSpace field equivalent: Range Date - Begin Date Expression
            - Required in field: :x: False
            - Data type: [String](../workflow/2-fill-out-templates.md/#string)
        -begin_date_standardized
            - ArchivesSpace field equivalent: Range Date - Begin Standardized Date
            - Required in field: :x: False
            - Data type: [String](../workflow/2-fill-out-templates.md/#string) - YYYY-MM-DD
        - begin_date_standardized_type
            - ArchivesSpace field equivalent: Range Date - Begin Standardized Date Type
            - Required in field: :x: False
            - Data type: [Controlled list](../workflow/2-fill-out-templates.md/#controlled-list) - Begin Date Standardized Type
        - end_date_expression
            - ArchivesSpace field equivalent: Range Date - End Date Expression
            - Required in field: :x: False
            - Data type: [String](../workflow/2-fill-out-templates.md/#string)
        - end_date_standardized
            - ArchivesSpace field equivalent: Range Date - End Standardized Date
            - Required in field: :x: False
            - Data type: YYYY-MM-DD
        - end_date_standardized_type
            - ArchivesSpace field equivalent: Range Date - End Standardized Date Type
            - Required in field: :x: False
            - Data type: [Controlled list](../workflow/2-fill-out-templates.md/#controlled-list) - End Date Standardized Type
    - Example: `date_type_structured==range;;date_certainty==approximate;;begin_date_expression==1985;;end_date_expression==2010`

### Columns related to `Description Information: Notes`
??? note "notes"
    - ArchivesSpace field equivalent: Single Part Note
    - Required in CSV: :x: False
    - Allows multiple values: :white_check_mark: True
    - Data type: [Subfield type](../workflow/2-fill-out-templates.md/#subfield-type)
    - Allowed subfields:
        - note_type
            - ArchivesSpace field equivalent: Note Type
            - Required in field: :white_check_mark: True
            - Data type: [Controlled list](../workflow/2-fill-out-templates.md/#controlled-list)
                - bioghist
                - mandate
                - legal_status
                - structure_or_genealogy
                - general_context
        - label
            - ArchivesSpace field equivalent: Label
            - Required in field: :x: False
            - Data type: [String](../workflow/2-fill-out-templates.md/#string)
        - publish
            - ArchivesSpace field equivalent: Publish
            - Required in field: :white_check_mark: True
            - Data type: [Boolean](../workflow/2-fill-out-templates.md/#boolean)
        - content
            - ArchivesSpace field equivalent: Content
            - Required in field: :white_check_mark: True
            - Data type: [String](../workflow/2-fill-out-templates.md/#string)
    - Additional information: The note and subnote both receive their publish status from the field `publish`. At this time, the content subfield only accepts string/free-text values.
    - Example: `note_type==bioghist;;publish==TRUE;;content==Sir Jay Azul Jr. II was born in Portland, Maine. He worked on ornithology projects at seven universities throughout his career.`

## :octicons-lock-16: Default values

These are values automatically added to each record and can only be changed by editing the `postPeopleAgents.py` script.

- `'jsonmodel_type': 'agent_person'`
- `'jsonmodel_type': 'name_person'`
- `'sort_name_auto_generate': True`
- `'authorized': True`
- `'is_display_name': True`
