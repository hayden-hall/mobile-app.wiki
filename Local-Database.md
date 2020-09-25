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

### Picklist
Manage Picklist options
|Field|Type|Description|
|-|-|-|
|localId| text, foreign key ||
|fieldName | text |Picklist file API name | 
|label | text |Display label of picklist option| 
|value | text |API Name of picklist option |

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

### Localization
|Field|Type|Description|
|-|-|-|
|localId| string, primary key, auto incremented ||
|type|string|'RecordType', 'PageLayoutSection', or 'PageLayoutItem' |
|name|string|Original record type API name, section label,<br>or field API name|
|label|string|Translated label|