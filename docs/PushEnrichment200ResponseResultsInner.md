# PushEnrichment200ResponseResultsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Index** | **int32** | Position of the record in the request. | 
**Status** | **string** | &#x60;attached&#x60;: stored for the documents in &#x60;documentIds&#x60;, at most 20 per hash or path. &#x60;pending&#x60;: no document matches yet; the record attaches when a file with this hash or connection and path arrives, within 30 days. &#x60;rejected&#x60;: see &#x60;reason&#x60;. | 
**DocumentIds** | Pointer to **[]string** |  | [optional] 
**Reason** | Pointer to **string** | Set with &#x60;rejected&#x60;. | [optional] 

## Methods

### NewPushEnrichment200ResponseResultsInner

`func NewPushEnrichment200ResponseResultsInner(index int32, status string, ) *PushEnrichment200ResponseResultsInner`

NewPushEnrichment200ResponseResultsInner instantiates a new PushEnrichment200ResponseResultsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPushEnrichment200ResponseResultsInnerWithDefaults

`func NewPushEnrichment200ResponseResultsInnerWithDefaults() *PushEnrichment200ResponseResultsInner`

NewPushEnrichment200ResponseResultsInnerWithDefaults instantiates a new PushEnrichment200ResponseResultsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetIndex

`func (o *PushEnrichment200ResponseResultsInner) GetIndex() int32`

GetIndex returns the Index field if non-nil, zero value otherwise.

### GetIndexOk

`func (o *PushEnrichment200ResponseResultsInner) GetIndexOk() (*int32, bool)`

GetIndexOk returns a tuple with the Index field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIndex

`func (o *PushEnrichment200ResponseResultsInner) SetIndex(v int32)`

SetIndex sets Index field to given value.


### GetStatus

`func (o *PushEnrichment200ResponseResultsInner) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *PushEnrichment200ResponseResultsInner) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *PushEnrichment200ResponseResultsInner) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetDocumentIds

`func (o *PushEnrichment200ResponseResultsInner) GetDocumentIds() []string`

GetDocumentIds returns the DocumentIds field if non-nil, zero value otherwise.

### GetDocumentIdsOk

`func (o *PushEnrichment200ResponseResultsInner) GetDocumentIdsOk() (*[]string, bool)`

GetDocumentIdsOk returns a tuple with the DocumentIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDocumentIds

`func (o *PushEnrichment200ResponseResultsInner) SetDocumentIds(v []string)`

SetDocumentIds sets DocumentIds field to given value.

### HasDocumentIds

`func (o *PushEnrichment200ResponseResultsInner) HasDocumentIds() bool`

HasDocumentIds returns a boolean if a field has been set.

### GetReason

`func (o *PushEnrichment200ResponseResultsInner) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *PushEnrichment200ResponseResultsInner) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *PushEnrichment200ResponseResultsInner) SetReason(v string)`

SetReason sets Reason field to given value.

### HasReason

`func (o *PushEnrichment200ResponseResultsInner) HasReason() bool`

HasReason returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


