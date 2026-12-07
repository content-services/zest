# PatchedserviceTaskProfilingConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** | Unique, non-empty name for the configuration. | [optional] 
**Repository** | Pointer to **string** | The repository to profile the task against. | [optional] 
**TaskName** | Pointer to **string** | Dotted path of a registered, dispatchable task to profile. | [optional] 
**Probability** | Pointer to **float64** | Sampling probability in the inclusive range 0.0 to 1.0. | [optional] 
**Profilers** | Pointer to **[]string** | Non-empty list of profiler names; each must be one of: memory, memray, pyinstrument. | [optional] 

## Methods

### NewPatchedserviceTaskProfilingConfig

`func NewPatchedserviceTaskProfilingConfig() *PatchedserviceTaskProfilingConfig`

NewPatchedserviceTaskProfilingConfig instantiates a new PatchedserviceTaskProfilingConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedserviceTaskProfilingConfigWithDefaults

`func NewPatchedserviceTaskProfilingConfigWithDefaults() *PatchedserviceTaskProfilingConfig`

NewPatchedserviceTaskProfilingConfigWithDefaults instantiates a new PatchedserviceTaskProfilingConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *PatchedserviceTaskProfilingConfig) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PatchedserviceTaskProfilingConfig) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PatchedserviceTaskProfilingConfig) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *PatchedserviceTaskProfilingConfig) HasName() bool`

HasName returns a boolean if a field has been set.

### GetRepository

`func (o *PatchedserviceTaskProfilingConfig) GetRepository() string`

GetRepository returns the Repository field if non-nil, zero value otherwise.

### GetRepositoryOk

`func (o *PatchedserviceTaskProfilingConfig) GetRepositoryOk() (*string, bool)`

GetRepositoryOk returns a tuple with the Repository field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepository

`func (o *PatchedserviceTaskProfilingConfig) SetRepository(v string)`

SetRepository sets Repository field to given value.

### HasRepository

`func (o *PatchedserviceTaskProfilingConfig) HasRepository() bool`

HasRepository returns a boolean if a field has been set.

### GetTaskName

`func (o *PatchedserviceTaskProfilingConfig) GetTaskName() string`

GetTaskName returns the TaskName field if non-nil, zero value otherwise.

### GetTaskNameOk

`func (o *PatchedserviceTaskProfilingConfig) GetTaskNameOk() (*string, bool)`

GetTaskNameOk returns a tuple with the TaskName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTaskName

`func (o *PatchedserviceTaskProfilingConfig) SetTaskName(v string)`

SetTaskName sets TaskName field to given value.

### HasTaskName

`func (o *PatchedserviceTaskProfilingConfig) HasTaskName() bool`

HasTaskName returns a boolean if a field has been set.

### GetProbability

`func (o *PatchedserviceTaskProfilingConfig) GetProbability() float64`

GetProbability returns the Probability field if non-nil, zero value otherwise.

### GetProbabilityOk

`func (o *PatchedserviceTaskProfilingConfig) GetProbabilityOk() (*float64, bool)`

GetProbabilityOk returns a tuple with the Probability field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProbability

`func (o *PatchedserviceTaskProfilingConfig) SetProbability(v float64)`

SetProbability sets Probability field to given value.

### HasProbability

`func (o *PatchedserviceTaskProfilingConfig) HasProbability() bool`

HasProbability returns a boolean if a field has been set.

### GetProfilers

`func (o *PatchedserviceTaskProfilingConfig) GetProfilers() []string`

GetProfilers returns the Profilers field if non-nil, zero value otherwise.

### GetProfilersOk

`func (o *PatchedserviceTaskProfilingConfig) GetProfilersOk() (*[]string, bool)`

GetProfilersOk returns a tuple with the Profilers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfilers

`func (o *PatchedserviceTaskProfilingConfig) SetProfilers(v []string)`

SetProfilers sets Profilers field to given value.

### HasProfilers

`func (o *PatchedserviceTaskProfilingConfig) HasProfilers() bool`

HasProfilers returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


