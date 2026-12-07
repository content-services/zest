# PatchedserviceKesselContentGuard

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** | The unique name. | [optional] 
**Description** | Pointer to **NullableString** | An optional description. | [optional] 
**Permission** | Pointer to **string** | Kessel permission the requesting principal must have on its org&#39;s default workspace, e.g. content_sources_repository_view. | [optional] 

## Methods

### NewPatchedserviceKesselContentGuard

`func NewPatchedserviceKesselContentGuard() *PatchedserviceKesselContentGuard`

NewPatchedserviceKesselContentGuard instantiates a new PatchedserviceKesselContentGuard object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedserviceKesselContentGuardWithDefaults

`func NewPatchedserviceKesselContentGuardWithDefaults() *PatchedserviceKesselContentGuard`

NewPatchedserviceKesselContentGuardWithDefaults instantiates a new PatchedserviceKesselContentGuard object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *PatchedserviceKesselContentGuard) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PatchedserviceKesselContentGuard) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PatchedserviceKesselContentGuard) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *PatchedserviceKesselContentGuard) HasName() bool`

HasName returns a boolean if a field has been set.

### GetDescription

`func (o *PatchedserviceKesselContentGuard) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PatchedserviceKesselContentGuard) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PatchedserviceKesselContentGuard) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PatchedserviceKesselContentGuard) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *PatchedserviceKesselContentGuard) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *PatchedserviceKesselContentGuard) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetPermission

`func (o *PatchedserviceKesselContentGuard) GetPermission() string`

GetPermission returns the Permission field if non-nil, zero value otherwise.

### GetPermissionOk

`func (o *PatchedserviceKesselContentGuard) GetPermissionOk() (*string, bool)`

GetPermissionOk returns a tuple with the Permission field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPermission

`func (o *PatchedserviceKesselContentGuard) SetPermission(v string)`

SetPermission sets Permission field to given value.

### HasPermission

`func (o *PatchedserviceKesselContentGuard) HasPermission() bool`

HasPermission returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


