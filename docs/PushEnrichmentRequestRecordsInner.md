# PushEnrichmentRequestRecordsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Schema** | **string** |  | 
**Subject** | [**PushEnrichmentRequestRecordsInnerSubject**](PushEnrichmentRequestRecordsInnerSubject.md) |  | 
**Producer** | [**PushEnrichmentRequestRecordsInnerProducer**](PushEnrichmentRequestRecordsInnerProducer.md) |  | 
**Labels** | Pointer to [**[]PushEnrichmentRequestRecordsInnerLabelsInner**](PushEnrichmentRequestRecordsInnerLabelsInner.md) |  | [optional] 
**Pii** | Pointer to [**PushEnrichmentRequestRecordsInnerPii**](PushEnrichmentRequestRecordsInnerPii.md) |  | [optional] 
**Acl** | Pointer to [**PushEnrichmentRequestRecordsInnerAcl**](PushEnrichmentRequestRecordsInnerAcl.md) |  | [optional] 
**Extra** | Pointer to [**map[string]PushEnrichmentRequestRecordsInnerExtraValue**](PushEnrichmentRequestRecordsInnerExtraValue.md) |  | [optional] 

## Methods

### NewPushEnrichmentRequestRecordsInner

`func NewPushEnrichmentRequestRecordsInner(schema string, subject PushEnrichmentRequestRecordsInnerSubject, producer PushEnrichmentRequestRecordsInnerProducer, ) *PushEnrichmentRequestRecordsInner`

NewPushEnrichmentRequestRecordsInner instantiates a new PushEnrichmentRequestRecordsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPushEnrichmentRequestRecordsInnerWithDefaults

`func NewPushEnrichmentRequestRecordsInnerWithDefaults() *PushEnrichmentRequestRecordsInner`

NewPushEnrichmentRequestRecordsInnerWithDefaults instantiates a new PushEnrichmentRequestRecordsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSchema

`func (o *PushEnrichmentRequestRecordsInner) GetSchema() string`

GetSchema returns the Schema field if non-nil, zero value otherwise.

### GetSchemaOk

`func (o *PushEnrichmentRequestRecordsInner) GetSchemaOk() (*string, bool)`

GetSchemaOk returns a tuple with the Schema field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSchema

`func (o *PushEnrichmentRequestRecordsInner) SetSchema(v string)`

SetSchema sets Schema field to given value.


### GetSubject

`func (o *PushEnrichmentRequestRecordsInner) GetSubject() PushEnrichmentRequestRecordsInnerSubject`

GetSubject returns the Subject field if non-nil, zero value otherwise.

### GetSubjectOk

`func (o *PushEnrichmentRequestRecordsInner) GetSubjectOk() (*PushEnrichmentRequestRecordsInnerSubject, bool)`

GetSubjectOk returns a tuple with the Subject field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubject

`func (o *PushEnrichmentRequestRecordsInner) SetSubject(v PushEnrichmentRequestRecordsInnerSubject)`

SetSubject sets Subject field to given value.


### GetProducer

`func (o *PushEnrichmentRequestRecordsInner) GetProducer() PushEnrichmentRequestRecordsInnerProducer`

GetProducer returns the Producer field if non-nil, zero value otherwise.

### GetProducerOk

`func (o *PushEnrichmentRequestRecordsInner) GetProducerOk() (*PushEnrichmentRequestRecordsInnerProducer, bool)`

GetProducerOk returns a tuple with the Producer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProducer

`func (o *PushEnrichmentRequestRecordsInner) SetProducer(v PushEnrichmentRequestRecordsInnerProducer)`

SetProducer sets Producer field to given value.


### GetLabels

`func (o *PushEnrichmentRequestRecordsInner) GetLabels() []PushEnrichmentRequestRecordsInnerLabelsInner`

GetLabels returns the Labels field if non-nil, zero value otherwise.

### GetLabelsOk

`func (o *PushEnrichmentRequestRecordsInner) GetLabelsOk() (*[]PushEnrichmentRequestRecordsInnerLabelsInner, bool)`

GetLabelsOk returns a tuple with the Labels field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabels

`func (o *PushEnrichmentRequestRecordsInner) SetLabels(v []PushEnrichmentRequestRecordsInnerLabelsInner)`

SetLabels sets Labels field to given value.

### HasLabels

`func (o *PushEnrichmentRequestRecordsInner) HasLabels() bool`

HasLabels returns a boolean if a field has been set.

### GetPii

`func (o *PushEnrichmentRequestRecordsInner) GetPii() PushEnrichmentRequestRecordsInnerPii`

GetPii returns the Pii field if non-nil, zero value otherwise.

### GetPiiOk

`func (o *PushEnrichmentRequestRecordsInner) GetPiiOk() (*PushEnrichmentRequestRecordsInnerPii, bool)`

GetPiiOk returns a tuple with the Pii field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPii

`func (o *PushEnrichmentRequestRecordsInner) SetPii(v PushEnrichmentRequestRecordsInnerPii)`

SetPii sets Pii field to given value.

### HasPii

`func (o *PushEnrichmentRequestRecordsInner) HasPii() bool`

HasPii returns a boolean if a field has been set.

### GetAcl

`func (o *PushEnrichmentRequestRecordsInner) GetAcl() PushEnrichmentRequestRecordsInnerAcl`

GetAcl returns the Acl field if non-nil, zero value otherwise.

### GetAclOk

`func (o *PushEnrichmentRequestRecordsInner) GetAclOk() (*PushEnrichmentRequestRecordsInnerAcl, bool)`

GetAclOk returns a tuple with the Acl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcl

`func (o *PushEnrichmentRequestRecordsInner) SetAcl(v PushEnrichmentRequestRecordsInnerAcl)`

SetAcl sets Acl field to given value.

### HasAcl

`func (o *PushEnrichmentRequestRecordsInner) HasAcl() bool`

HasAcl returns a boolean if a field has been set.

### GetExtra

`func (o *PushEnrichmentRequestRecordsInner) GetExtra() map[string]PushEnrichmentRequestRecordsInnerExtraValue`

GetExtra returns the Extra field if non-nil, zero value otherwise.

### GetExtraOk

`func (o *PushEnrichmentRequestRecordsInner) GetExtraOk() (*map[string]PushEnrichmentRequestRecordsInnerExtraValue, bool)`

GetExtraOk returns a tuple with the Extra field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExtra

`func (o *PushEnrichmentRequestRecordsInner) SetExtra(v map[string]PushEnrichmentRequestRecordsInnerExtraValue)`

SetExtra sets Extra field to given value.

### HasExtra

`func (o *PushEnrichmentRequestRecordsInner) HasExtra() bool`

HasExtra returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


