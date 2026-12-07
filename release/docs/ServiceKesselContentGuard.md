# ServiceKesselContentGuard

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | The unique name. | 
**Description** | Pointer to **NullableString** | An optional description. | [optional] 
**Permission** | **string** | Kessel permission the requesting principal must have on its org&#39;s default workspace, e.g. content_sources_repository_view. | 

## Methods

### NewServiceKesselContentGuard

`func NewServiceKesselContentGuard(name string, permission string, ) *ServiceKesselContentGuard`

NewServiceKesselContentGuard instantiates a new ServiceKesselContentGuard object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServiceKesselContentGuardWithDefaults

`func NewServiceKesselContentGuardWithDefaults() *ServiceKesselContentGuard`

NewServiceKesselContentGuardWithDefaults instantiates a new ServiceKesselContentGuard object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *ServiceKesselContentGuard) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ServiceKesselContentGuard) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ServiceKesselContentGuard) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *ServiceKesselContentGuard) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ServiceKesselContentGuard) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ServiceKesselContentGuard) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *ServiceKesselContentGuard) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *ServiceKesselContentGuard) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *ServiceKesselContentGuard) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetPermission

`func (o *ServiceKesselContentGuard) GetPermission() string`

GetPermission returns the Permission field if non-nil, zero value otherwise.

### GetPermissionOk

`func (o *ServiceKesselContentGuard) GetPermissionOk() (*string, bool)`

GetPermissionOk returns a tuple with the Permission field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPermission

`func (o *ServiceKesselContentGuard) SetPermission(v string)`

SetPermission sets Permission field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


