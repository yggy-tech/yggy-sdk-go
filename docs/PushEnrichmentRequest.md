# PushEnrichmentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Records** | [**[]PushEnrichmentRequestRecordsInner**](PushEnrichmentRequestRecordsInner.md) | One to 100 records. | 

## Methods

### NewPushEnrichmentRequest

`func NewPushEnrichmentRequest(records []PushEnrichmentRequestRecordsInner, ) *PushEnrichmentRequest`

NewPushEnrichmentRequest instantiates a new PushEnrichmentRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPushEnrichmentRequestWithDefaults

`func NewPushEnrichmentRequestWithDefaults() *PushEnrichmentRequest`

NewPushEnrichmentRequestWithDefaults instantiates a new PushEnrichmentRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRecords

`func (o *PushEnrichmentRequest) GetRecords() []PushEnrichmentRequestRecordsInner`

GetRecords returns the Records field if non-nil, zero value otherwise.

### GetRecordsOk

`func (o *PushEnrichmentRequest) GetRecordsOk() (*[]PushEnrichmentRequestRecordsInner, bool)`

GetRecordsOk returns a tuple with the Records field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecords

`func (o *PushEnrichmentRequest) SetRecords(v []PushEnrichmentRequestRecordsInner)`

SetRecords sets Records field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


