# \EnrichmentAPI

All URIs are relative to *https://api.yggy.tech*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetDocumentEnrichment**](EnrichmentAPI.md#GetDocumentEnrichment) | **Get** /api/v1/documents/{id}/enrichment | Read a document&#39;s enrichment
[**ListEnrichmentServices**](EnrichmentAPI.md#ListEnrichmentServices) | **Get** /api/v1/enrichment/services | List enrichment services
[**PushEnrichment**](EnrichmentAPI.md#PushEnrichment) | **Put** /api/v1/enrichment | Send enrichment records for documents



## GetDocumentEnrichment

> GetDocumentEnrichment200Response GetDocumentEnrichment(ctx, id).PrincipalLimit(principalLimit).PrincipalOffset(principalOffset).XYggyOrganizationId(xYggyOrganizationId).Execute()

Read a document's enrichment



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/yggy-tech/yggy-sdk-go"
)

func main() {
	id := "id_example" // string | 
	principalLimit := int32(56) // int32 |  (optional)
	principalOffset := int32(56) // int32 |  (optional)
	xYggyOrganizationId := "xYggyOrganizationId_example" // string |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.EnrichmentAPI.GetDocumentEnrichment(context.Background(), id).PrincipalLimit(principalLimit).PrincipalOffset(principalOffset).XYggyOrganizationId(xYggyOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `EnrichmentAPI.GetDocumentEnrichment``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetDocumentEnrichment`: GetDocumentEnrichment200Response
	fmt.Fprintf(os.Stdout, "Response from `EnrichmentAPI.GetDocumentEnrichment`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetDocumentEnrichmentRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **principalLimit** | **int32** |  | 
 **principalOffset** | **int32** |  | 
 **xYggyOrganizationId** | **string** |  | 

### Return type

[**GetDocumentEnrichment200Response**](GetDocumentEnrichment200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListEnrichmentServices

> ListEnrichmentServices200Response ListEnrichmentServices(ctx).XYggyOrganizationId(xYggyOrganizationId).Execute()

List enrichment services



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/yggy-tech/yggy-sdk-go"
)

func main() {
	xYggyOrganizationId := "xYggyOrganizationId_example" // string |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.EnrichmentAPI.ListEnrichmentServices(context.Background()).XYggyOrganizationId(xYggyOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `EnrichmentAPI.ListEnrichmentServices``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListEnrichmentServices`: ListEnrichmentServices200Response
	fmt.Fprintf(os.Stdout, "Response from `EnrichmentAPI.ListEnrichmentServices`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListEnrichmentServicesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xYggyOrganizationId** | **string** |  | 

### Return type

[**ListEnrichmentServices200Response**](ListEnrichmentServices200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PushEnrichment

> PushEnrichment200Response PushEnrichment(ctx).PushEnrichmentRequest(pushEnrichmentRequest).XYggyOrganizationId(xYggyOrganizationId).Execute()

Send enrichment records for documents



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/yggy-tech/yggy-sdk-go"
)

func main() {
	pushEnrichmentRequest := *openapiclient.NewPushEnrichmentRequest([]openapiclient.PushEnrichmentRequestRecordsInner{*openapiclient.NewPushEnrichmentRequestRecordsInner("Schema_example", *openapiclient.NewPushEnrichmentRequestRecordsInnerSubject(), *openapiclient.NewPushEnrichmentRequestRecordsInnerProducer("Name_example"))}) // PushEnrichmentRequest | 
	xYggyOrganizationId := "xYggyOrganizationId_example" // string |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.EnrichmentAPI.PushEnrichment(context.Background()).PushEnrichmentRequest(pushEnrichmentRequest).XYggyOrganizationId(xYggyOrganizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `EnrichmentAPI.PushEnrichment``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PushEnrichment`: PushEnrichment200Response
	fmt.Fprintf(os.Stdout, "Response from `EnrichmentAPI.PushEnrichment`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiPushEnrichmentRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pushEnrichmentRequest** | [**PushEnrichmentRequest**](PushEnrichmentRequest.md) |  | 
 **xYggyOrganizationId** | **string** |  | 

### Return type

[**PushEnrichment200Response**](PushEnrichment200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

