### Requirements

***
**Party Management**
>In the **workspace/BAM** folder, there is a **PartyType.xml** document that describes the parties in the system. (e.g. person, institute, project, group). The PartyType.xml (worspace/BAM/PartyType.xml) need to have three important nodes.

1. Party type for a person in the system

`<PartyType Name="Person" >`\
			`<Attribute Name="FirstName" DisplayName="First Name" type="String" isValueOptional="false" isMain="true"/>`\
			`<Attribute Name="LastName" DisplayName="Last Name" isValueOptional="false" isMain="true" />`\
			`<Attribute Name="EMail" type="String" />`\
			`<Attribute Name="Phone" type="String" />`\
			`<Attribute Name="Mobile" type="String" />`\
			`<Attribute Name="Fax" type="String" />`\
			`<Attribute Name="Street" type="String" />`\
			`<Attribute Name="ZipCode" type="String" />`\
			`<Attribute Name="City" type="String" />`\
			`<Attribute Name="Country" type="String" />`\
			`<Attribute Name="Website" type="String" />`\
			`<Attribute Name="ORCID" type="String" condition="[Fax]==324" />`\
			`<Attribute Name="VIAF" type="String" />`\
		`</PartyType>`


2. there must be a dataset party type

`<PartyType Name="Dataset" SystemType="true" >`\
`<Attribute Name="Id" type="String" isValueOptional="false" isMain="true" isUnique="true"/>`\
`<Attribute Name="Name" type="String" isValueOptional="true" />`\
`</PartyType>`

3. and a party relationship type

`<PartyRelationshipType Name="Owner" IndicatesHierarchy="false" >`\
			`<PartyTypesPairs>`\
				`<PartyTypesPair SourceType="Person" TargetType="Dataset" Title="Owner" PermissionsTemplate="Download, Write,delete ,Grant"/>`\
			`</PartyTypesPairs>`\
		`</PartyRelationshipType>`


***
**Mapping** 
>For each metadata structure there must be a mapping between the person or person type in the metadata structure with the party type for a person in the system. For the initial metadata structures the mapping exist but for new one the mapping needs to be done.

[How to Map -> Link to Manual ...]

[Example for the ABCD Schema]

> the basic person type in ABCD Schema is call **MicroAgentP** and the system person type from the party management is called **Person**. 

![[Screenshot Mapping Person and MicroAgentP]](https://github.com/BEXIS2/Documents/blob/master/Images/Wiki/v2.12/DIM/Mapping_ABCD_to_System_Person.PNG)

> in the system there is a relationship with the name **owner**. This relationship needs to map a person in the metadata structure but **not to a type**.

>e.g. In the ABCD Schema there is an **owner** node with a child called **person** and this person has an attribute **full name**.

![[Screenshot of the metadata form where the owner is shown with the person node and the fullname attr]](https://github.com/BEXIS2/Documents/blob/master/Images/Wiki/v2.12/DDM/Abcd_owner_person_fullname.PNG)

![[Example of a owner mapping]](https://github.com/BEXIS2/Documents/blob/master/Images/Wiki/v2.12/DIM/ABCD_owner_mapping.PNG)

***
**Entering data in the metadata form for testing**

1. Create a dataset with a metadata structure that is prepared with the mapping.
2. Try to enter a name of a person into the name field of the owner.
3. If there is a party in the system, then a autocomplete should have a selection of persons.
4. select one person form the autocomplete dropdown.
5. Save the dataset

-> test data in database
-> login with the user that you have entered and try to see the data

 
