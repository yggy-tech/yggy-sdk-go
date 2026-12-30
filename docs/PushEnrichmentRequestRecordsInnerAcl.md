# PushEnrichmentRequestRecordsInnerAcl

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**SourceSystem** | Pointer to **string** |  | [optional] 
**Everyone** | Pointer to **bool** |  | [optional] 
**Principals** | Pointer to [**[]PushEnrichmentRequestRecordsInnerAclPrincipalsInner**](PushEnrichmentRequestRecordsInnerAclPrincipalsInner.md) |  | [optional] [default to []]
**CapturedAt** | Pointer to **time.Time** |  | [optional] 

## Methods

### NewPushEnrichmentRequestRecordsInnerAcl

`func NewPushEnrichmentRequestRecordsInnerAcl() *PushEnrichmentRequestRecordsInnerAcl`

NewPushEnrichmentRequestRecordsInnerAcl instantiates a new PushEnrichmentRequestRecordsInnerAcl object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPushEnrichmentRequestRecordsInnerAclWithDefaults

`func NewPushEnrichmentRequestRecordsInnerAclWithDefaults() *PushEnrichmentRequestRecordsInnerAcl`

NewPushEnrichmentRequestRecordsInnerAclWithDefaults instantiates a new PushEnrichmentRequestRecordsInnerAcl object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSourceSystem

`func (o *PushEnrichmentRequestRecordsInnerAcl) GetSourceSystem() string`

GetSourceSystem returns the SourceSystem field if non-nil, zero value otherwise.

### GetSourceSystemOk

`func (o *PushEnrichmentRequestRecordsInnerAcl) GetSourceSystemOk() (*string, bool)`

GetSourceSystemOk returns a tuple with the SourceSystem field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceSystem

`func (o *PushEnrichmentRequestRecordsInnerAcl) SetSourceSystem(v string)`

SetSourceSystem sets SourceSystem field to given value.

### HasSourceSystem

`func (o *PushEnrichmentRequestRecordsInnerAcl) HasSourceSystem() bool`

HasSourceSystem returns a boolean if a field has been set.

### GetEveryone

`func (o *PushEnrichmentRequestRecordsInnerAcl) GetEveryone() bool`

GetEveryone returns the Everyone field if non-nil, zero value otherwise.

### GetEveryoneOk

`func (o *PushEnrichmentRequestRecordsInnerAcl) GetEveryoneOk() (*bool, bool)`

GetEveryoneOk returns a tuple with the Everyone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEveryone

`func (o *PushEnrichmentRequestRecordsInnerAcl) SetEveryone(v bool)`

SetEveryone sets Everyone field to given value.

### HasEveryone

`func (o *PushEnrichmentRequestRecordsInnerAcl) HasEveryone() bool`

HasEveryone returns a boolean if a field has been set.

### GetPrincipals

`func (o *PushEnrichmentRequestRecordsInnerAcl) GetPrincipals() []PushEnrichmentRequestRecordsInnerAclPrincipalsInner`

GetPrincipals returns the Principals field if non-nil, zero value otherwise.

### GetPrincipalsOk

`func (o *PushEnrichmentRequestRecordsInnerAcl) GetPrincipalsOk() (*[]PushEnrichmentRequestRecordsInnerAclPrincipalsInner, bool)`

GetPrincipalsOk returns a tuple with the Principals field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrincipals

`func (o *PushEnrichmentRequestRecordsInnerAcl) SetPrincipals(v []PushEnrichmentRequestRecordsInnerAclPrincipalsInner)`

SetPrincipals sets Principals field to given value.

### HasPrincipals

`func (o *PushEnrichmentRequestRecordsInnerAcl) HasPrincipals() bool`

HasPrincipals returns a boolean if a field has been set.

### GetCapturedAt

`func (o *PushEnrichmentRequestRecordsInnerAcl) GetCapturedAt() time.Time`

GetCapturedAt returns the CapturedAt field if non-nil, zero value otherwise.

### GetCapturedAtOk

`func (o *PushEnrichmentRequestRecordsInnerAcl) GetCapturedAtOk() (*time.Time, bool)`

GetCapturedAtOk returns a tuple with the CapturedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCapturedAt

`func (o *PushEnrichmentRequestRecordsInnerAcl) SetCapturedAt(v time.Time)`

SetCapturedAt sets CapturedAt field to given value.

### HasCapturedAt

`func (o *PushEnrichmentRequestRecordsInnerAcl) HasCapturedAt() bool`

HasCapturedAt returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


