# ListProjects200ResponseProjectsInnerStorage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**State** | **string** | &#x60;archiving&#x60; and &#x60;restoring&#x60; run in the background; anything but &#x60;active&#x60; is read-only. | 
**ArchivedAt** | **NullableString** | Null unless the project is archived | 
**ArchiveBytes** | **NullableInt32** | Size of the archive; null unless archived | 
**SearchIncomplete** | **bool** | True after a restore while search by meaning is still being completed. The facts are already back. | 

## Methods

### NewListProjects200ResponseProjectsInnerStorage

`func NewListProjects200ResponseProjectsInnerStorage(state string, archivedAt NullableString, archiveBytes NullableInt32, searchIncomplete bool, ) *ListProjects200ResponseProjectsInnerStorage`

NewListProjects200ResponseProjectsInnerStorage instantiates a new ListProjects200ResponseProjectsInnerStorage object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListProjects200ResponseProjectsInnerStorageWithDefaults

`func NewListProjects200ResponseProjectsInnerStorageWithDefaults() *ListProjects200ResponseProjectsInnerStorage`

NewListProjects200ResponseProjectsInnerStorageWithDefaults instantiates a new ListProjects200ResponseProjectsInnerStorage object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetState

`func (o *ListProjects200ResponseProjectsInnerStorage) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *ListProjects200ResponseProjectsInnerStorage) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *ListProjects200ResponseProjectsInnerStorage) SetState(v string)`

SetState sets State field to given value.


### GetArchivedAt

`func (o *ListProjects200ResponseProjectsInnerStorage) GetArchivedAt() string`

GetArchivedAt returns the ArchivedAt field if non-nil, zero value otherwise.

### GetArchivedAtOk

`func (o *ListProjects200ResponseProjectsInnerStorage) GetArchivedAtOk() (*string, bool)`

GetArchivedAtOk returns a tuple with the ArchivedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArchivedAt

`func (o *ListProjects200ResponseProjectsInnerStorage) SetArchivedAt(v string)`

SetArchivedAt sets ArchivedAt field to given value.


### SetArchivedAtNil

`func (o *ListProjects200ResponseProjectsInnerStorage) SetArchivedAtNil(b bool)`

 SetArchivedAtNil sets the value for ArchivedAt to be an explicit nil

### UnsetArchivedAt
`func (o *ListProjects200ResponseProjectsInnerStorage) UnsetArchivedAt()`

UnsetArchivedAt ensures that no value is present for ArchivedAt, not even an explicit nil
### GetArchiveBytes

`func (o *ListProjects200ResponseProjectsInnerStorage) GetArchiveBytes() int32`

GetArchiveBytes returns the ArchiveBytes field if non-nil, zero value otherwise.

### GetArchiveBytesOk

`func (o *ListProjects200ResponseProjectsInnerStorage) GetArchiveBytesOk() (*int32, bool)`

GetArchiveBytesOk returns a tuple with the ArchiveBytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArchiveBytes

`func (o *ListProjects200ResponseProjectsInnerStorage) SetArchiveBytes(v int32)`

SetArchiveBytes sets ArchiveBytes field to given value.


### SetArchiveBytesNil

`func (o *ListProjects200ResponseProjectsInnerStorage) SetArchiveBytesNil(b bool)`

 SetArchiveBytesNil sets the value for ArchiveBytes to be an explicit nil

### UnsetArchiveBytes
`func (o *ListProjects200ResponseProjectsInnerStorage) UnsetArchiveBytes()`

UnsetArchiveBytes ensures that no value is present for ArchiveBytes, not even an explicit nil
### GetSearchIncomplete

`func (o *ListProjects200ResponseProjectsInnerStorage) GetSearchIncomplete() bool`

GetSearchIncomplete returns the SearchIncomplete field if non-nil, zero value otherwise.

### GetSearchIncompleteOk

`func (o *ListProjects200ResponseProjectsInnerStorage) GetSearchIncompleteOk() (*bool, bool)`

GetSearchIncompleteOk returns a tuple with the SearchIncomplete field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSearchIncomplete

`func (o *ListProjects200ResponseProjectsInnerStorage) SetSearchIncomplete(v bool)`

SetSearchIncomplete sets SearchIncomplete field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


