# ServiceTaskProfilingConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | Unique, non-empty name for the configuration. | 
**Repository** | **string** | The repository to profile the task against. | 
**TaskName** | **string** | Dotted path of a registered, dispatchable task to profile. | 
**Probability** | **float64** | Sampling probability in the inclusive range 0.0 to 1.0. | 
**Profilers** | **[]string** | Non-empty list of profiler names; each must be one of: memory, memray, pyinstrument. | 

## Methods

### NewServiceTaskProfilingConfig

`func NewServiceTaskProfilingConfig(name string, repository string, taskName string, probability float64, profilers []string, ) *ServiceTaskProfilingConfig`

NewServiceTaskProfilingConfig instantiates a new ServiceTaskProfilingConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServiceTaskProfilingConfigWithDefaults

`func NewServiceTaskProfilingConfigWithDefaults() *ServiceTaskProfilingConfig`

NewServiceTaskProfilingConfigWithDefaults instantiates a new ServiceTaskProfilingConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *ServiceTaskProfilingConfig) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ServiceTaskProfilingConfig) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ServiceTaskProfilingConfig) SetName(v string)`

SetName sets Name field to given value.


### GetRepository

`func (o *ServiceTaskProfilingConfig) GetRepository() string`

GetRepository returns the Repository field if non-nil, zero value otherwise.

### GetRepositoryOk

`func (o *ServiceTaskProfilingConfig) GetRepositoryOk() (*string, bool)`

GetRepositoryOk returns a tuple with the Repository field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepository

`func (o *ServiceTaskProfilingConfig) SetRepository(v string)`

SetRepository sets Repository field to given value.


### GetTaskName

`func (o *ServiceTaskProfilingConfig) GetTaskName() string`

GetTaskName returns the TaskName field if non-nil, zero value otherwise.

### GetTaskNameOk

`func (o *ServiceTaskProfilingConfig) GetTaskNameOk() (*string, bool)`

GetTaskNameOk returns a tuple with the TaskName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTaskName

`func (o *ServiceTaskProfilingConfig) SetTaskName(v string)`

SetTaskName sets TaskName field to given value.


### GetProbability

`func (o *ServiceTaskProfilingConfig) GetProbability() float64`

GetProbability returns the Probability field if non-nil, zero value otherwise.

### GetProbabilityOk

`func (o *ServiceTaskProfilingConfig) GetProbabilityOk() (*float64, bool)`

GetProbabilityOk returns a tuple with the Probability field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProbability

`func (o *ServiceTaskProfilingConfig) SetProbability(v float64)`

SetProbability sets Probability field to given value.


### GetProfilers

`func (o *ServiceTaskProfilingConfig) GetProfilers() []string`

GetProfilers returns the Profilers field if non-nil, zero value otherwise.

### GetProfilersOk

`func (o *ServiceTaskProfilingConfig) GetProfilersOk() (*[]string, bool)`

GetProfilersOk returns a tuple with the Profilers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfilers

`func (o *ServiceTaskProfilingConfig) SetProfilers(v []string)`

SetProfilers sets Profilers field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


