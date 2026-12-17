# \TaskProfilingConfigAPI

All URIs are relative to *http://127.0.0.1:24882*

Method | HTTP request | Description
------------- | ------------- | -------------
[**TaskProfilingConfigCreate**](TaskProfilingConfigAPI.md#TaskProfilingConfigCreate) | **Post** /api/pulp/{pulp_domain}/api/v3/task_profiling_config/ | Create a task profiling config
[**TaskProfilingConfigDelete**](TaskProfilingConfigAPI.md#TaskProfilingConfigDelete) | **Delete** /{service_task_profiling_config_href} | Delete a task profiling config
[**TaskProfilingConfigList**](TaskProfilingConfigAPI.md#TaskProfilingConfigList) | **Get** /api/pulp/{pulp_domain}/api/v3/task_profiling_config/ | List task profiling configs
[**TaskProfilingConfigPartialUpdate**](TaskProfilingConfigAPI.md#TaskProfilingConfigPartialUpdate) | **Patch** /{service_task_profiling_config_href} | Update a task profiling config
[**TaskProfilingConfigRead**](TaskProfilingConfigAPI.md#TaskProfilingConfigRead) | **Get** /{service_task_profiling_config_href} | Inspect a task profiling config
[**TaskProfilingConfigUpdate**](TaskProfilingConfigAPI.md#TaskProfilingConfigUpdate) | **Put** /{service_task_profiling_config_href} | Update a task profiling config



## TaskProfilingConfigCreate

> ServiceTaskProfilingConfigResponse TaskProfilingConfigCreate(ctx, pulpDomain).ServiceTaskProfilingConfig(serviceTaskProfilingConfig).XTaskDiagnostics(xTaskDiagnostics).Execute()

Create a task profiling config



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/content-services/zest/release/v2026"
)

func main() {
	pulpDomain := "pulpDomain_example" // string | 
	serviceTaskProfilingConfig := *openapiclient.NewServiceTaskProfilingConfig("Name_example", "Repository_example", "TaskName_example", float64(123), []string{"Profilers_example"}) // ServiceTaskProfilingConfig | 
	xTaskDiagnostics := []string{"Inner_example"} // []string | List of profilers to use on tasks. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TaskProfilingConfigAPI.TaskProfilingConfigCreate(context.Background(), pulpDomain).ServiceTaskProfilingConfig(serviceTaskProfilingConfig).XTaskDiagnostics(xTaskDiagnostics).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TaskProfilingConfigAPI.TaskProfilingConfigCreate``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `TaskProfilingConfigCreate`: ServiceTaskProfilingConfigResponse
	fmt.Fprintf(os.Stdout, "Response from `TaskProfilingConfigAPI.TaskProfilingConfigCreate`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**pulpDomain** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiTaskProfilingConfigCreateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **serviceTaskProfilingConfig** | [**ServiceTaskProfilingConfig**](ServiceTaskProfilingConfig.md) |  | 
 **xTaskDiagnostics** | **[]string** | List of profilers to use on tasks. | 

### Return type

[**ServiceTaskProfilingConfigResponse**](ServiceTaskProfilingConfigResponse.md)

### Authorization

[basicAuth](../README.md#basicAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json, application/x-www-form-urlencoded, multipart/form-data
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## TaskProfilingConfigDelete

> TaskProfilingConfigDelete(ctx, serviceTaskProfilingConfigHref).XTaskDiagnostics(xTaskDiagnostics).Execute()

Delete a task profiling config



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/content-services/zest/release/v2026"
)

func main() {
	serviceTaskProfilingConfigHref := "serviceTaskProfilingConfigHref_example" // string | 
	xTaskDiagnostics := []string{"Inner_example"} // []string | List of profilers to use on tasks. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.TaskProfilingConfigAPI.TaskProfilingConfigDelete(context.Background(), serviceTaskProfilingConfigHref).XTaskDiagnostics(xTaskDiagnostics).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TaskProfilingConfigAPI.TaskProfilingConfigDelete``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serviceTaskProfilingConfigHref** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiTaskProfilingConfigDeleteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xTaskDiagnostics** | **[]string** | List of profilers to use on tasks. | 

### Return type

 (empty response body)

### Authorization

[basicAuth](../README.md#basicAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## TaskProfilingConfigList

> PaginatedserviceTaskProfilingConfigResponseList TaskProfilingConfigList(ctx, pulpDomain).XTaskDiagnostics(xTaskDiagnostics).Limit(limit).Offset(offset).Fields(fields).ExcludeFields(excludeFields).Execute()

List task profiling configs



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/content-services/zest/release/v2026"
)

func main() {
	pulpDomain := "pulpDomain_example" // string | 
	xTaskDiagnostics := []string{"Inner_example"} // []string | List of profilers to use on tasks. (optional)
	limit := int32(56) // int32 | Number of results to return per page. (optional)
	offset := int32(56) // int32 | The initial index from which to return the results. (optional)
	fields := []string{"Inner_example"} // []string | A list of fields to include in the response. (optional)
	excludeFields := []string{"Inner_example"} // []string | A list of fields to exclude from the response. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TaskProfilingConfigAPI.TaskProfilingConfigList(context.Background(), pulpDomain).XTaskDiagnostics(xTaskDiagnostics).Limit(limit).Offset(offset).Fields(fields).ExcludeFields(excludeFields).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TaskProfilingConfigAPI.TaskProfilingConfigList``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `TaskProfilingConfigList`: PaginatedserviceTaskProfilingConfigResponseList
	fmt.Fprintf(os.Stdout, "Response from `TaskProfilingConfigAPI.TaskProfilingConfigList`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**pulpDomain** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiTaskProfilingConfigListRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xTaskDiagnostics** | **[]string** | List of profilers to use on tasks. | 
 **limit** | **int32** | Number of results to return per page. | 
 **offset** | **int32** | The initial index from which to return the results. | 
 **fields** | **[]string** | A list of fields to include in the response. | 
 **excludeFields** | **[]string** | A list of fields to exclude from the response. | 

### Return type

[**PaginatedserviceTaskProfilingConfigResponseList**](PaginatedserviceTaskProfilingConfigResponseList.md)

### Authorization

[basicAuth](../README.md#basicAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## TaskProfilingConfigPartialUpdate

> ServiceTaskProfilingConfigResponse TaskProfilingConfigPartialUpdate(ctx, serviceTaskProfilingConfigHref).PatchedserviceTaskProfilingConfig(patchedserviceTaskProfilingConfig).XTaskDiagnostics(xTaskDiagnostics).Execute()

Update a task profiling config



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/content-services/zest/release/v2026"
)

func main() {
	serviceTaskProfilingConfigHref := "serviceTaskProfilingConfigHref_example" // string | 
	patchedserviceTaskProfilingConfig := *openapiclient.NewPatchedserviceTaskProfilingConfig() // PatchedserviceTaskProfilingConfig | 
	xTaskDiagnostics := []string{"Inner_example"} // []string | List of profilers to use on tasks. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TaskProfilingConfigAPI.TaskProfilingConfigPartialUpdate(context.Background(), serviceTaskProfilingConfigHref).PatchedserviceTaskProfilingConfig(patchedserviceTaskProfilingConfig).XTaskDiagnostics(xTaskDiagnostics).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TaskProfilingConfigAPI.TaskProfilingConfigPartialUpdate``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `TaskProfilingConfigPartialUpdate`: ServiceTaskProfilingConfigResponse
	fmt.Fprintf(os.Stdout, "Response from `TaskProfilingConfigAPI.TaskProfilingConfigPartialUpdate`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serviceTaskProfilingConfigHref** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiTaskProfilingConfigPartialUpdateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **patchedserviceTaskProfilingConfig** | [**PatchedserviceTaskProfilingConfig**](PatchedserviceTaskProfilingConfig.md) |  | 
 **xTaskDiagnostics** | **[]string** | List of profilers to use on tasks. | 

### Return type

[**ServiceTaskProfilingConfigResponse**](ServiceTaskProfilingConfigResponse.md)

### Authorization

[basicAuth](../README.md#basicAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json, application/x-www-form-urlencoded, multipart/form-data
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## TaskProfilingConfigRead

> ServiceTaskProfilingConfigResponse TaskProfilingConfigRead(ctx, serviceTaskProfilingConfigHref).XTaskDiagnostics(xTaskDiagnostics).Fields(fields).ExcludeFields(excludeFields).Execute()

Inspect a task profiling config



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/content-services/zest/release/v2026"
)

func main() {
	serviceTaskProfilingConfigHref := "serviceTaskProfilingConfigHref_example" // string | 
	xTaskDiagnostics := []string{"Inner_example"} // []string | List of profilers to use on tasks. (optional)
	fields := []string{"Inner_example"} // []string | A list of fields to include in the response. (optional)
	excludeFields := []string{"Inner_example"} // []string | A list of fields to exclude from the response. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TaskProfilingConfigAPI.TaskProfilingConfigRead(context.Background(), serviceTaskProfilingConfigHref).XTaskDiagnostics(xTaskDiagnostics).Fields(fields).ExcludeFields(excludeFields).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TaskProfilingConfigAPI.TaskProfilingConfigRead``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `TaskProfilingConfigRead`: ServiceTaskProfilingConfigResponse
	fmt.Fprintf(os.Stdout, "Response from `TaskProfilingConfigAPI.TaskProfilingConfigRead`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serviceTaskProfilingConfigHref** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiTaskProfilingConfigReadRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xTaskDiagnostics** | **[]string** | List of profilers to use on tasks. | 
 **fields** | **[]string** | A list of fields to include in the response. | 
 **excludeFields** | **[]string** | A list of fields to exclude from the response. | 

### Return type

[**ServiceTaskProfilingConfigResponse**](ServiceTaskProfilingConfigResponse.md)

### Authorization

[basicAuth](../README.md#basicAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## TaskProfilingConfigUpdate

> ServiceTaskProfilingConfigResponse TaskProfilingConfigUpdate(ctx, serviceTaskProfilingConfigHref).ServiceTaskProfilingConfig(serviceTaskProfilingConfig).XTaskDiagnostics(xTaskDiagnostics).Execute()

Update a task profiling config



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/content-services/zest/release/v2026"
)

func main() {
	serviceTaskProfilingConfigHref := "serviceTaskProfilingConfigHref_example" // string | 
	serviceTaskProfilingConfig := *openapiclient.NewServiceTaskProfilingConfig("Name_example", "Repository_example", "TaskName_example", float64(123), []string{"Profilers_example"}) // ServiceTaskProfilingConfig | 
	xTaskDiagnostics := []string{"Inner_example"} // []string | List of profilers to use on tasks. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TaskProfilingConfigAPI.TaskProfilingConfigUpdate(context.Background(), serviceTaskProfilingConfigHref).ServiceTaskProfilingConfig(serviceTaskProfilingConfig).XTaskDiagnostics(xTaskDiagnostics).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TaskProfilingConfigAPI.TaskProfilingConfigUpdate``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `TaskProfilingConfigUpdate`: ServiceTaskProfilingConfigResponse
	fmt.Fprintf(os.Stdout, "Response from `TaskProfilingConfigAPI.TaskProfilingConfigUpdate`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serviceTaskProfilingConfigHref** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiTaskProfilingConfigUpdateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **serviceTaskProfilingConfig** | [**ServiceTaskProfilingConfig**](ServiceTaskProfilingConfig.md) |  | 
 **xTaskDiagnostics** | **[]string** | List of profilers to use on tasks. | 

### Return type

[**ServiceTaskProfilingConfigResponse**](ServiceTaskProfilingConfigResponse.md)

### Authorization

[basicAuth](../README.md#basicAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json, application/x-www-form-urlencoded, multipart/form-data
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

