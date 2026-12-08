# GetDocumentEnrichment200ResponseRecordsInnerAcl

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**SourceSystem** | **NullableString** |  | 
**Everyone** | **NullableBool** |  | 
**CapturedAt** | **NullableString** |  | 
**PrincipalCount** | **int32** |  | 
**Principals** | [**[]GetDocumentEnrichment200ResponseRecordsInnerAclPrincipalsInner**](GetDocumentEnrichment200ResponseRecordsInnerAclPrincipalsInner.md) |  | 
**PrincipalsTruncated** | **bool** | More principals than returned; page with principalOffset. | 
**PrincipalsHidden** | **bool** | The caller lacks &#x60;sourceAccess:read&#x60;: &#x60;principals&#x60; is empty, &#x60;principalCount&#x60; stays. | 

## Methods

### NewGetDocumentEnrichment200ResponseRecordsInnerAcl

`func NewGetDocumentEnrichment200ResponseRecordsInnerAcl(sourceSystem NullableString, everyone NullableBool, capturedAt NullableString, principalCount int32, principals []GetDocumentEnrichment200ResponseRecordsInnerAclPrincipalsInner, principalsTruncated bool, principalsHidden bool, ) *GetDocumentEnrichment200ResponseRecordsInnerAcl`

NewGetDocumentEnrichment200ResponseRecordsInnerAcl instantiates a new GetDocumentEnrichment200ResponseRecordsInnerAcl object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetDocumentEnrichment200ResponseRecordsInnerAclWithDefaults

`func NewGetDocumentEnrichment200ResponseRecordsInnerAclWithDefaults() *GetDocumentEnrichment200ResponseRecordsInnerAcl`

NewGetDocumentEnrichment200ResponseRecordsInnerAclWithDefaults instantiates a new GetDocumentEnrichment200ResponseRecordsInnerAcl object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSourceSystem

`func (o *GetDocumentEnrichment200ResponseRecordsInnerAcl) GetSourceSystem() string`

GetSourceSystem returns the SourceSystem field if non-nil, zero value otherwise.

### GetSourceSystemOk

`func (o *GetDocumentEnrichment200ResponseRecordsInnerAcl) GetSourceSystemOk() (*string, bool)`

GetSourceSystemOk returns a tuple with the SourceSystem field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceSystem

`func (o *GetDocumentEnrichment200ResponseRecordsInnerAcl) SetSourceSystem(v string)`

SetSourceSystem sets SourceSystem field to given value.


### SetSourceSystemNil

`func (o *GetDocumentEnrichment200ResponseRecordsInnerAcl) SetSourceSystemNil(b bool)`

 SetSourceSystemNil sets the value for SourceSystem to be an explicit nil

### UnsetSourceSystem
`func (o *GetDocumentEnrichment200ResponseRecordsInnerAcl) UnsetSourceSystem()`

UnsetSourceSystem ensures that no value is present for SourceSystem, not even an explicit nil
### GetEveryone

`func (o *GetDocumentEnrichment200ResponseRecordsInnerAcl) GetEveryone() bool`

GetEveryone returns the Everyone field if non-nil, zero value otherwise.

### GetEveryoneOk

`func (o *GetDocumentEnrichment200ResponseRecordsInnerAcl) GetEveryoneOk() (*bool, bool)`

GetEveryoneOk returns a tuple with the Everyone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEveryone

`func (o *GetDocumentEnrichment200ResponseRecordsInnerAcl) SetEveryone(v bool)`

SetEveryone sets Everyone field to given value.


### SetEveryoneNil

`func (o *GetDocumentEnrichment200ResponseRecordsInnerAcl) SetEveryoneNil(b bool)`

 SetEveryoneNil sets the value for Everyone to be an explicit nil

### UnsetEveryone
`func (o *GetDocumentEnrichment200ResponseRecordsInnerAcl) UnsetEveryone()`

UnsetEveryone ensures that no value is present for Everyone, not even an explicit nil
### GetCapturedAt

`func (o *GetDocumentEnrichment200ResponseRecordsInnerAcl) GetCapturedAt() string`

GetCapturedAt returns the CapturedAt field if non-nil, zero value otherwise.

### GetCapturedAtOk

`func (o *GetDocumentEnrichment200ResponseRecordsInnerAcl) GetCapturedAtOk() (*string, bool)`

GetCapturedAtOk returns a tuple with the CapturedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCapturedAt

`func (o *GetDocumentEnrichment200ResponseRecordsInnerAcl) SetCapturedAt(v string)`

SetCapturedAt sets CapturedAt field to given value.


### SetCapturedAtNil

`func (o *GetDocumentEnrichment200ResponseRecordsInnerAcl) SetCapturedAtNil(b bool)`

 SetCapturedAtNil sets the value for CapturedAt to be an explicit nil

### UnsetCapturedAt
`func (o *GetDocumentEnrichment200ResponseRecordsInnerAcl) UnsetCapturedAt()`

UnsetCapturedAt ensures that no value is present for CapturedAt, not even an explicit nil
### GetPrincipalCount

`func (o *GetDocumentEnrichment200ResponseRecordsInnerAcl) GetPrincipalCount() int32`

GetPrincipalCount returns the PrincipalCount field if non-nil, zero value otherwise.

### GetPrincipalCountOk

`func (o *GetDocumentEnrichment200ResponseRecordsInnerAcl) GetPrincipalCountOk() (*int32, bool)`

GetPrincipalCountOk returns a tuple with the PrincipalCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrincipalCount

`func (o *GetDocumentEnrichment200ResponseRecordsInnerAcl) SetPrincipalCount(v int32)`

SetPrincipalCount sets PrincipalCount field to given value.


### GetPrincipals

`func (o *GetDocumentEnrichment200ResponseRecordsInnerAcl) GetPrincipals() []GetDocumentEnrichment200ResponseRecordsInnerAclPrincipalsInner`

GetPrincipals returns the Principals field if non-nil, zero value otherwise.

### GetPrincipalsOk

`func (o *GetDocumentEnrichment200ResponseRecordsInnerAcl) GetPrincipalsOk() (*[]GetDocumentEnrichment200ResponseRecordsInnerAclPrincipalsInner, bool)`

GetPrincipalsOk returns a tuple with the Principals field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrincipals

`func (o *GetDocumentEnrichment200ResponseRecordsInnerAcl) SetPrincipals(v []GetDocumentEnrichment200ResponseRecordsInnerAclPrincipalsInner)`

SetPrincipals sets Principals field to given value.


### GetPrincipalsTruncated

`func (o *GetDocumentEnrichment200ResponseRecordsInnerAcl) GetPrincipalsTruncated() bool`

GetPrincipalsTruncated returns the PrincipalsTruncated field if non-nil, zero value otherwise.

### GetPrincipalsTruncatedOk

`func (o *GetDocumentEnrichment200ResponseRecordsInnerAcl) GetPrincipalsTruncatedOk() (*bool, bool)`

GetPrincipalsTruncatedOk returns a tuple with the PrincipalsTruncated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrincipalsTruncated

`func (o *GetDocumentEnrichment200ResponseRecordsInnerAcl) SetPrincipalsTruncated(v bool)`

SetPrincipalsTruncated sets PrincipalsTruncated field to given value.


### GetPrincipalsHidden

`func (o *GetDocumentEnrichment200ResponseRecordsInnerAcl) GetPrincipalsHidden() bool`

GetPrincipalsHidden returns the PrincipalsHidden field if non-nil, zero value otherwise.

### GetPrincipalsHiddenOk

`func (o *GetDocumentEnrichment200ResponseRecordsInnerAcl) GetPrincipalsHiddenOk() (*bool, bool)`

GetPrincipalsHiddenOk returns a tuple with the PrincipalsHidden field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrincipalsHidden

`func (o *GetDocumentEnrichment200ResponseRecordsInnerAcl) SetPrincipalsHidden(v bool)`

SetPrincipalsHidden sets PrincipalsHidden field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


