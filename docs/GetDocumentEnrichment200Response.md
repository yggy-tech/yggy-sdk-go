# GetDocumentEnrichment200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DocumentId** | **string** |  | 
**Records** | [**[]GetDocumentEnrichment200ResponseRecordsInner**](GetDocumentEnrichment200ResponseRecordsInner.md) |  | 

## Methods

### NewGetDocumentEnrichment200Response

`func NewGetDocumentEnrichment200Response(documentId string, records []GetDocumentEnrichment200ResponseRecordsInner, ) *GetDocumentEnrichment200Response`

NewGetDocumentEnrichment200Response instantiates a new GetDocumentEnrichment200Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetDocumentEnrichment200ResponseWithDefaults

`func NewGetDocumentEnrichment200ResponseWithDefaults() *GetDocumentEnrichment200Response`

NewGetDocumentEnrichment200ResponseWithDefaults instantiates a new GetDocumentEnrichment200Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDocumentId

`func (o *GetDocumentEnrichment200Response) GetDocumentId() string`

GetDocumentId returns the DocumentId field if non-nil, zero value otherwise.

### GetDocumentIdOk

`func (o *GetDocumentEnrichment200Response) GetDocumentIdOk() (*string, bool)`

GetDocumentIdOk returns a tuple with the DocumentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDocumentId

`func (o *GetDocumentEnrichment200Response) SetDocumentId(v string)`

SetDocumentId sets DocumentId field to given value.


### GetRecords

`func (o *GetDocumentEnrichment200Response) GetRecords() []GetDocumentEnrichment200ResponseRecordsInner`

GetRecords returns the Records field if non-nil, zero value otherwise.

### GetRecordsOk

`func (o *GetDocumentEnrichment200Response) GetRecordsOk() (*[]GetDocumentEnrichment200ResponseRecordsInner, bool)`

GetRecordsOk returns a tuple with the Records field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecords

`func (o *GetDocumentEnrichment200Response) SetRecords(v []GetDocumentEnrichment200ResponseRecordsInner)`

SetRecords sets Records field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


