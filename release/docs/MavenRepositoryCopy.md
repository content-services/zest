# MavenRepositoryCopy

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BaseVersion** | **string** | A repository version whose content will be copied verbatim into a new version of this repository. Its maven-metadata.xml, HTML index pages and package units are reused instead of being regenerated. | 

## Methods

### NewMavenRepositoryCopy

`func NewMavenRepositoryCopy(baseVersion string, ) *MavenRepositoryCopy`

NewMavenRepositoryCopy instantiates a new MavenRepositoryCopy object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMavenRepositoryCopyWithDefaults

`func NewMavenRepositoryCopyWithDefaults() *MavenRepositoryCopy`

NewMavenRepositoryCopyWithDefaults instantiates a new MavenRepositoryCopy object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBaseVersion

`func (o *MavenRepositoryCopy) GetBaseVersion() string`

GetBaseVersion returns the BaseVersion field if non-nil, zero value otherwise.

### GetBaseVersionOk

`func (o *MavenRepositoryCopy) GetBaseVersionOk() (*string, bool)`

GetBaseVersionOk returns a tuple with the BaseVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBaseVersion

`func (o *MavenRepositoryCopy) SetBaseVersion(v string)`

SetBaseVersion sets BaseVersion field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


