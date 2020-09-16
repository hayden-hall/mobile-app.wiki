The mobile app use `expo-sqlite` to store survey records and page layout metadata locally.

* [RecordType](#recordtype)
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

### PageLayoutItem
Manage page layout sections and fields on the sections. Note that the table is not normalized for simplicity.

|Field|Type|Description|
|-|-|-|
|localId| text, primary key, auto incremented | Unique key for page layout field metadata locally stored|
|pageLayoutId | text ||
|pageLayoutLabel | text ||
|sectionLabel | text ||
|fieldName | text || 
|fieldLabel | text || 
|fieldType | text ||

### Survey
|Field|Type|Description|
|-|-|-|
|localId| string, primary key, auto incremented |Unique key for survey locally stored|
|(Fields in your survey object)| | |