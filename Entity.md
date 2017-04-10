## Entity

The following methods can be used in `IdentityProvider` and `ServiceProvider`

### Properties
#### entityMeta
Get the Metadata object
#### entitySetting
Get the Setting object

### Methods
#### getEntityID ()
Get the entity ID specifies in metadata<br/>
#### getEntitySetting ()
Get the entity Setting
#### parseMetadata ()
Get the essential elements from metadata
#### getMetadata ()
Get the metadata in XML format
#### exportMetadata (exportFile)
* `exportFile <string>` File path where the metadata exports to (e.g. ./path/mymetadata.xml)