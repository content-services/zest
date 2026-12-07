# ServiceTaskProfilingConfigResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PulpHref** | Pointer to **string** |  | [optional] [readonly] 
**Prn** | Pointer to **string** | The Pulp Resource Name (PRN). | [optional] [readonly] 
**PulpCreated** | Pointer to **time.Time** | Timestamp of creation. | [optional] [readonly] 
**PulpLastUpdated** | Pointer to **time.Time** | Timestamp of the last time this resource was updated. Note: for immutable resources - like content, repository versions, and publication - pulp_created and pulp_last_updated dates will be the same. | [optional] [readonly] 
**Name** | **string** | Unique, non-empty name for the configuration. | 
**Repository** | **string** | The repository to profile the task against. | 
**TaskName** | **string** | Dotted path of a registered, dispatchable task to profile. | 
**Probability** | **float64** | Sampling probability in the inclusive range 0.0 to 1.0. | 
**Profilers** | **[]string** | Non-empty list of profiler names; each must be one of: memory, memray, pyinstrument. | 

## Methods

### NewServiceTaskProfilingConfigResponse

`func NewServiceTaskProfilingConfigResponse(name string, repository string, taskName string, probability float64, profilers []string, ) *ServiceTaskProfilingConfigResponse`

NewServiceTaskProfilingConfigResponse instantiates a new ServiceTaskProfilingConfigResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServiceTaskProfilingConfigResponseWithDefaults

`func NewServiceTaskProfilingConfigResponseWithDefaults() *ServiceTaskProfilingConfigResponse`

NewServiceTaskProfilingConfigResponseWithDefaults instantiates a new ServiceTaskProfilingConfigResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPulpHref

`func (o *ServiceTaskProfilingConfigResponse) GetPulpHref() string`

GetPulpHref returns the PulpHref field if non-nil, zero value otherwise.

### GetPulpHrefOk

`func (o *ServiceTaskProfilingConfigResponse) GetPulpHrefOk() (*string, bool)`

GetPulpHrefOk returns a tuple with the PulpHref field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPulpHref

`func (o *ServiceTaskProfilingConfigResponse) SetPulpHref(v string)`

SetPulpHref sets PulpHref field to given value.

### HasPulpHref

`func (o *ServiceTaskProfilingConfigResponse) HasPulpHref() bool`

HasPulpHref returns a boolean if a field has been set.

### GetPrn

`func (o *ServiceTaskProfilingConfigResponse) GetPrn() string`

GetPrn returns the Prn field if non-nil, zero value otherwise.

### GetPrnOk

`func (o *ServiceTaskProfilingConfigResponse) GetPrnOk() (*string, bool)`

GetPrnOk returns a tuple with the Prn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrn

`func (o *ServiceTaskProfilingConfigResponse) SetPrn(v string)`

SetPrn sets Prn field to given value.

### HasPrn

`func (o *ServiceTaskProfilingConfigResponse) HasPrn() bool`

HasPrn returns a boolean if a field has been set.

### GetPulpCreated

`func (o *ServiceTaskProfilingConfigResponse) GetPulpCreated() time.Time`

GetPulpCreated returns the PulpCreated field if non-nil, zero value otherwise.

### GetPulpCreatedOk

`func (o *ServiceTaskProfilingConfigResponse) GetPulpCreatedOk() (*time.Time, bool)`

GetPulpCreatedOk returns a tuple with the PulpCreated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPulpCreated

`func (o *ServiceTaskProfilingConfigResponse) SetPulpCreated(v time.Time)`

SetPulpCreated sets PulpCreated field to given value.

### HasPulpCreated

`func (o *ServiceTaskProfilingConfigResponse) HasPulpCreated() bool`

HasPulpCreated returns a boolean if a field has been set.

### GetPulpLastUpdated

`func (o *ServiceTaskProfilingConfigResponse) GetPulpLastUpdated() time.Time`

GetPulpLastUpdated returns the PulpLastUpdated field if non-nil, zero value otherwise.

### GetPulpLastUpdatedOk

`func (o *ServiceTaskProfilingConfigResponse) GetPulpLastUpdatedOk() (*time.Time, bool)`

GetPulpLastUpdatedOk returns a tuple with the PulpLastUpdated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPulpLastUpdated

`func (o *ServiceTaskProfilingConfigResponse) SetPulpLastUpdated(v time.Time)`

SetPulpLastUpdated sets PulpLastUpdated field to given value.

### HasPulpLastUpdated

`func (o *ServiceTaskProfilingConfigResponse) HasPulpLastUpdated() bool`

HasPulpLastUpdated returns a boolean if a field has been set.

### GetName

`func (o *ServiceTaskProfilingConfigResponse) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ServiceTaskProfilingConfigResponse) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ServiceTaskProfilingConfigResponse) SetName(v string)`

SetName sets Name field to given value.


### GetRepository

`func (o *ServiceTaskProfilingConfigResponse) GetRepository() string`

GetRepository returns the Repository field if non-nil, zero value otherwise.

### GetRepositoryOk

`func (o *ServiceTaskProfilingConfigResponse) GetRepositoryOk() (*string, bool)`

GetRepositoryOk returns a tuple with the Repository field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepository

`func (o *ServiceTaskProfilingConfigResponse) SetRepository(v string)`

SetRepository sets Repository field to given value.


### GetTaskName

`func (o *ServiceTaskProfilingConfigResponse) GetTaskName() string`

GetTaskName returns the TaskName field if non-nil, zero value otherwise.

### GetTaskNameOk

`func (o *ServiceTaskProfilingConfigResponse) GetTaskNameOk() (*string, bool)`

GetTaskNameOk returns a tuple with the TaskName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTaskName

`func (o *ServiceTaskProfilingConfigResponse) SetTaskName(v string)`

SetTaskName sets TaskName field to given value.


### GetProbability

`func (o *ServiceTaskProfilingConfigResponse) GetProbability() float64`

GetProbability returns the Probability field if non-nil, zero value otherwise.

### GetProbabilityOk

`func (o *ServiceTaskProfilingConfigResponse) GetProbabilityOk() (*float64, bool)`

GetProbabilityOk returns a tuple with the Probability field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProbability

`func (o *ServiceTaskProfilingConfigResponse) SetProbability(v float64)`

SetProbability sets Probability field to given value.


### GetProfilers

`func (o *ServiceTaskProfilingConfigResponse) GetProfilers() []string`

GetProfilers returns the Profilers field if non-nil, zero value otherwise.

### GetProfilersOk

`func (o *ServiceTaskProfilingConfigResponse) GetProfilersOk() (*[]string, bool)`

GetProfilersOk returns a tuple with the Profilers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfilers

`func (o *ServiceTaskProfilingConfigResponse) SetProfilers(v []string)`

SetProfilers sets Profilers field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


