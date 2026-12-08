# GetDocumentEnrichment200ResponseRecordsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Producer** | [**GetDocumentEnrichment200ResponseRecordsInnerProducer**](GetDocumentEnrichment200ResponseRecordsInnerProducer.md) |  | 
**Schema** | **string** |  | 
**DocumentVersion** | **NullableInt32** |  | 
**Labels** | [**[]GetDocumentEnrichment200ResponseRecordsInnerLabelsInner**](GetDocumentEnrichment200ResponseRecordsInnerLabelsInner.md) |  | 
**Pii** | [**[]GetDocumentEnrichment200ResponseRecordsInnerPiiInner**](GetDocumentEnrichment200ResponseRecordsInnerPiiInner.md) |  | 
**Acl** | [**GetDocumentEnrichment200ResponseRecordsInnerAcl**](GetDocumentEnrichment200ResponseRecordsInnerAcl.md) |  | 
**Extra** | [**map[string]GetDocumentEnrichment200ResponseRecordsInnerExtraValue**](GetDocumentEnrichment200ResponseRecordsInnerExtraValue.md) |  | 
**ReceivedAt** | **string** |  | 

## Methods

### NewGetDocumentEnrichment200ResponseRecordsInner

`func NewGetDocumentEnrichment200ResponseRecordsInner(producer GetDocumentEnrichment200ResponseRecordsInnerProducer, schema string, documentVersion NullableInt32, labels []GetDocumentEnrichment200ResponseRecordsInnerLabelsInner, pii []GetDocumentEnrichment200ResponseRecordsInnerPiiInner, acl GetDocumentEnrichment200ResponseRecordsInnerAcl, extra map[string]GetDocumentEnrichment200ResponseRecordsInnerExtraValue, receivedAt string, ) *GetDocumentEnrichment200ResponseRecordsInner`

NewGetDocumentEnrichment200ResponseRecordsInner instantiates a new GetDocumentEnrichment200ResponseRecordsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetDocumentEnrichment200ResponseRecordsInnerWithDefaults

`func NewGetDocumentEnrichment200ResponseRecordsInnerWithDefaults() *GetDocumentEnrichment200ResponseRecordsInner`

NewGetDocumentEnrichment200ResponseRecordsInnerWithDefaults instantiates a new GetDocumentEnrichment200ResponseRecordsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProducer

`func (o *GetDocumentEnrichment200ResponseRecordsInner) GetProducer() GetDocumentEnrichment200ResponseRecordsInnerProducer`

GetProducer returns the Producer field if non-nil, zero value otherwise.

### GetProducerOk

`func (o *GetDocumentEnrichment200ResponseRecordsInner) GetProducerOk() (*GetDocumentEnrichment200ResponseRecordsInnerProducer, bool)`

GetProducerOk returns a tuple with the Producer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProducer

`func (o *GetDocumentEnrichment200ResponseRecordsInner) SetProducer(v GetDocumentEnrichment200ResponseRecordsInnerProducer)`

SetProducer sets Producer field to given value.


### GetSchema

`func (o *GetDocumentEnrichment200ResponseRecordsInner) GetSchema() string`

GetSchema returns the Schema field if non-nil, zero value otherwise.

### GetSchemaOk

`func (o *GetDocumentEnrichment200ResponseRecordsInner) GetSchemaOk() (*string, bool)`

GetSchemaOk returns a tuple with the Schema field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSchema

`func (o *GetDocumentEnrichment200ResponseRecordsInner) SetSchema(v string)`

SetSchema sets Schema field to given value.


### GetDocumentVersion

`func (o *GetDocumentEnrichment200ResponseRecordsInner) GetDocumentVersion() int32`

GetDocumentVersion returns the DocumentVersion field if non-nil, zero value otherwise.

### GetDocumentVersionOk

`func (o *GetDocumentEnrichment200ResponseRecordsInner) GetDocumentVersionOk() (*int32, bool)`

GetDocumentVersionOk returns a tuple with the DocumentVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDocumentVersion

`func (o *GetDocumentEnrichment200ResponseRecordsInner) SetDocumentVersion(v int32)`

SetDocumentVersion sets DocumentVersion field to given value.


### SetDocumentVersionNil

`func (o *GetDocumentEnrichment200ResponseRecordsInner) SetDocumentVersionNil(b bool)`

 SetDocumentVersionNil sets the value for DocumentVersion to be an explicit nil

### UnsetDocumentVersion
`func (o *GetDocumentEnrichment200ResponseRecordsInner) UnsetDocumentVersion()`

UnsetDocumentVersion ensures that no value is present for DocumentVersion, not even an explicit nil
### GetLabels

`func (o *GetDocumentEnrichment200ResponseRecordsInner) GetLabels() []GetDocumentEnrichment200ResponseRecordsInnerLabelsInner`

GetLabels returns the Labels field if non-nil, zero value otherwise.

### GetLabelsOk

`func (o *GetDocumentEnrichment200ResponseRecordsInner) GetLabelsOk() (*[]GetDocumentEnrichment200ResponseRecordsInnerLabelsInner, bool)`

GetLabelsOk returns a tuple with the Labels field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabels

`func (o *GetDocumentEnrichment200ResponseRecordsInner) SetLabels(v []GetDocumentEnrichment200ResponseRecordsInnerLabelsInner)`

SetLabels sets Labels field to given value.


### GetPii

`func (o *GetDocumentEnrichment200ResponseRecordsInner) GetPii() []GetDocumentEnrichment200ResponseRecordsInnerPiiInner`

GetPii returns the Pii field if non-nil, zero value otherwise.

### GetPiiOk

`func (o *GetDocumentEnrichment200ResponseRecordsInner) GetPiiOk() (*[]GetDocumentEnrichment200ResponseRecordsInnerPiiInner, bool)`

GetPiiOk returns a tuple with the Pii field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPii

`func (o *GetDocumentEnrichment200ResponseRecordsInner) SetPii(v []GetDocumentEnrichment200ResponseRecordsInnerPiiInner)`

SetPii sets Pii field to given value.


### SetPiiNil

`func (o *GetDocumentEnrichment200ResponseRecordsInner) SetPiiNil(b bool)`

 SetPiiNil sets the value for Pii to be an explicit nil

### UnsetPii
`func (o *GetDocumentEnrichment200ResponseRecordsInner) UnsetPii()`

UnsetPii ensures that no value is present for Pii, not even an explicit nil
### GetAcl

`func (o *GetDocumentEnrichment200ResponseRecordsInner) GetAcl() GetDocumentEnrichment200ResponseRecordsInnerAcl`

GetAcl returns the Acl field if non-nil, zero value otherwise.

### GetAclOk

`func (o *GetDocumentEnrichment200ResponseRecordsInner) GetAclOk() (*GetDocumentEnrichment200ResponseRecordsInnerAcl, bool)`

GetAclOk returns a tuple with the Acl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcl

`func (o *GetDocumentEnrichment200ResponseRecordsInner) SetAcl(v GetDocumentEnrichment200ResponseRecordsInnerAcl)`

SetAcl sets Acl field to given value.


### GetExtra

`func (o *GetDocumentEnrichment200ResponseRecordsInner) GetExtra() map[string]GetDocumentEnrichment200ResponseRecordsInnerExtraValue`

GetExtra returns the Extra field if non-nil, zero value otherwise.

### GetExtraOk

`func (o *GetDocumentEnrichment200ResponseRecordsInner) GetExtraOk() (*map[string]GetDocumentEnrichment200ResponseRecordsInnerExtraValue, bool)`

GetExtraOk returns a tuple with the Extra field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExtra

`func (o *GetDocumentEnrichment200ResponseRecordsInner) SetExtra(v map[string]GetDocumentEnrichment200ResponseRecordsInnerExtraValue)`

SetExtra sets Extra field to given value.


### GetReceivedAt

`func (o *GetDocumentEnrichment200ResponseRecordsInner) GetReceivedAt() string`

GetReceivedAt returns the ReceivedAt field if non-nil, zero value otherwise.

### GetReceivedAtOk

`func (o *GetDocumentEnrichment200ResponseRecordsInner) GetReceivedAtOk() (*string, bool)`

GetReceivedAtOk returns a tuple with the ReceivedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReceivedAt

`func (o *GetDocumentEnrichment200ResponseRecordsInner) SetReceivedAt(v string)`

SetReceivedAt sets ReceivedAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


