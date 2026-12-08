# ListDocumentTriples200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Triples** | [**[]ListDocumentTriples200ResponseTriplesInner**](ListDocumentTriples200ResponseTriplesInner.md) |  | 
**Count** | **float32** | Triples in this page | 
**HasMore** | **bool** | True when more triples follow this page | 
**NextOffset** | Pointer to **float32** | Pass as &#x60;offset&#x60; to read the next page | [optional] 

## Methods

### NewListDocumentTriples200Response

`func NewListDocumentTriples200Response(triples []ListDocumentTriples200ResponseTriplesInner, count float32, hasMore bool, ) *ListDocumentTriples200Response`

NewListDocumentTriples200Response instantiates a new ListDocumentTriples200Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListDocumentTriples200ResponseWithDefaults

`func NewListDocumentTriples200ResponseWithDefaults() *ListDocumentTriples200Response`

NewListDocumentTriples200ResponseWithDefaults instantiates a new ListDocumentTriples200Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTriples

`func (o *ListDocumentTriples200Response) GetTriples() []ListDocumentTriples200ResponseTriplesInner`

GetTriples returns the Triples field if non-nil, zero value otherwise.

### GetTriplesOk

`func (o *ListDocumentTriples200Response) GetTriplesOk() (*[]ListDocumentTriples200ResponseTriplesInner, bool)`

GetTriplesOk returns a tuple with the Triples field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTriples

`func (o *ListDocumentTriples200Response) SetTriples(v []ListDocumentTriples200ResponseTriplesInner)`

SetTriples sets Triples field to given value.


### GetCount

`func (o *ListDocumentTriples200Response) GetCount() float32`

GetCount returns the Count field if non-nil, zero value otherwise.

### GetCountOk

`func (o *ListDocumentTriples200Response) GetCountOk() (*float32, bool)`

GetCountOk returns a tuple with the Count field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCount

`func (o *ListDocumentTriples200Response) SetCount(v float32)`

SetCount sets Count field to given value.


### GetHasMore

`func (o *ListDocumentTriples200Response) GetHasMore() bool`

GetHasMore returns the HasMore field if non-nil, zero value otherwise.

### GetHasMoreOk

`func (o *ListDocumentTriples200Response) GetHasMoreOk() (*bool, bool)`

GetHasMoreOk returns a tuple with the HasMore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasMore

`func (o *ListDocumentTriples200Response) SetHasMore(v bool)`

SetHasMore sets HasMore field to given value.


### GetNextOffset

`func (o *ListDocumentTriples200Response) GetNextOffset() float32`

GetNextOffset returns the NextOffset field if non-nil, zero value otherwise.

### GetNextOffsetOk

`func (o *ListDocumentTriples200Response) GetNextOffsetOk() (*float32, bool)`

GetNextOffsetOk returns a tuple with the NextOffset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextOffset

`func (o *ListDocumentTriples200Response) SetNextOffset(v float32)`

SetNextOffset sets NextOffset field to given value.

### HasNextOffset

`func (o *ListDocumentTriples200Response) HasNextOffset() bool`

HasNextOffset returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


