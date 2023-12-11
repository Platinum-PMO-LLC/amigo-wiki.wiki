# Introduction

<p align="justify">Data Mapping Register, as the name would indicate, is part of our integrated core around the data aspects. But it's also part of a work package and we'll talk about that. Where we're establishing the data and mapping register within a given work package.
Now, a data mapping register is some special functionality that is used to create a work package where the user needs to document the transformation of data from one system to another. The data mapping registers are typically created when documenting a deliverable that has a deliverable type. That is it is a data migration or an interface because those are the two primary types of deliverables that require moving data from one place to another. This functionality allows the user to create multiple data mapping register records, and to move field-level data from one place to another. It also allows the user to create transformation rules associated with each one of these data mapping register records to instruct the developer on just how to transform that field-level data from one system to another.</p>

## Key Relationship

![DataMappingRegister](https://user-images.githubusercontent.com/85743317/171118809-f6360958-f212-4124-95b7-9ac2b7a95fc1.jpeg)

## Important Field Dependencies

<html>
<body>
<!--StartFragment-->

Object | Usage Notes | Visibility | Filter & Search Criteria
-- | -- | -- | --
Organization | Any changes in the Organization record will be updated in Deliverable | The users invited to the Organization record will have access to the particular Data Mapping Register | [Organization](https://github.com/Platinum-PMO-LLC/amigo-wiki/wiki/Organization-(Detail-Page))
Portfolio | Any changes in the Portfolio record will be updated in the Data Mapping Register | The users Invited in the associated Organization and Portfolio will have access to the particular Data Mapping Register | [Portfolio](https://github.com/Platinum-PMO-LLC/amigo-wiki/wiki/Portfolio-(Detail-Page))
Program | Any changes in the Program record will be updated in the Data Mapping Register | The users invited to the associated Organization, Portfolio and Program record will have access to the particular Data Mapping Register | [Program](https://github.com/Platinum-PMO-LLC/amigo-wiki/wiki/Program-(Detail-Page))
Project | Any changes in the Project record will be updated in the Data Mapping Register | The users invited to the associated Organization, Portfolio and Program record will have access to the particular Data Mapping Register | [Project](https://github.com/Platinum-PMO-LLC/amigo-wiki/wiki/Projects-(Detail-Page))
Deliverable | Any changes in the Deliverable record will be updated in the Data Mapping Register | The users invited to the associated Organization, Portfolio and Program record will have access to the particular Data Mapping Register | [Deliverable](https://github.com/Platinum-PMO-LLC/amigo-wiki/wiki/Deliverables-(Detail-Page))
Work Package | Any changes in the Work Package record will be updated in the Data Mapping Register | The users invited to the associated Organization, Portfolio and Program record will have access to the particular Data Mapping Register | [Work Package](https://github.com/Platinum-PMO-LLC/amigo-wiki/wiki/Work-Packages-(Detail-Page))
System | Any changes in the System record will be updated in the Data Mapping Register | The users invited to the associated Organization, Portfolio and Program record will have access to the particular Data Mapping Register | [System](https://github.com/Platinum-PMO-LLC/amigo-wiki/wiki/Systems-(Detail-Page))
Data Table | Any changes in the Data Table record will be updated in the Data Mapping Register | The users invited to the associated Organization, Portfolio and Program record will have access to the particular Data Mapping Register | [Data Table](https://github.com/Platinum-PMO-LLC/amigo-wiki/wiki/Data-Tables-(Detail-Page))
Data Field | Any changes in the Data Field record will be updated in the Data Mapping Register | The users invited to the associated Organization, Portfolio and Program record will have access to the particular Data Mapping Register | [Data Field](https://github.com/Platinum-PMO-LLC/amigo-wiki/wiki/Data-Fields-(Detail-Page))

<!--EndFragment-->
</body>
</html>

## Available features

### Add New Rule

### Data Mapping Rules

## Business Usage

## References - [Data](https://github.com/Platinum-PMO-LLC/amigo-wiki/wiki/Data), [Organization](https://github.com/Platinum-PMO-LLC/amigo-wiki/wiki/Organization-(Road-Map))