The mobile app use `expo-sqlite` to store survey records and page layout metadata locally.

* [RecordType](#recordtype)
* [PageLayoutSection](#pagelayoutsection)
* [PageLayoutItem](#pagelayoutitem)
* [Survey](#survey)

## Tables
Table name uses upper camel case and fields use lower camel case.
### RecordType
|Field|Type|Description|
|-|-|-|
|name| text, primary key | |
|label| text | |
|recordTypeId | text | |
|layoutId | text | |

### PageLayoutSection
Manage page layout sections.

|Field|Type|Description|
|-|-|-|
|id| text, primary key | Section Id|
|layoutId | text ||
|sectionLabel | text ||

### PageLayoutItem
Manage page layout items on the section

|Field|Type|Description|
|-|-|-|
|sectionId| text, foreign key ||
|fieldName | text || 
|fieldLabel | text || 
|fieldType | text ||

### Survey
|Field|Type|Description|
|-|-|-|
|localId| string, primary key, auto incremented |Unique key for survey locally stored|
|(Fields in your survey object)| | |