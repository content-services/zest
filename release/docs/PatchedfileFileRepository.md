# PatchedfileFileRepository

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PulpLabels** | Pointer to **map[string]string** |  | [optional] 
**Name** | Pointer to **string** | A unique name for this repository. | [optional] 
**Description** | Pointer to **NullableString** | An optional description. | [optional] 
**RetainRepoVersions** | Pointer to **NullableInt64** | Retain X versions of the repository. Default is null which retains all versions. | [optional] 
**RetainCheckpoints** | Pointer to **NullableInt64** | Retain X checkpoint publications for the repository. Default is null which retains all checkpoints. | [optional] 
**Remote** | Pointer to **NullableString** | An optional remote to use by default when syncing. | [optional] 
**Autopublish** | Pointer to **bool** | Whether to automatically create publications for new repository versions, and update any distributions pointing to this repository. | [optional] [default to false]
**Manifest** | Pointer to **NullableString** | Filename to use for manifest file containing metadata for all the files. | [optional] [default to "PULP_MANIFEST"]
**Sha256sums** | Pointer to [**Sha256sumsEnum**](Sha256sumsEnum.md) | Whether to generate SHA256SUMS files, and where to place them. &#39;root&#39; writes a single file at the root of the repository, &#39;directory&#39; writes one in every directory. Each file lists every file below it, with paths relative to itself.* &#x60;disabled&#x60; - Do not generate SHA256SUMS files.* &#x60;root&#x60; - Generate a single SHA256SUMS at the root of the repository, listing every file by its path relative to the root.* &#x60;directory&#x60; - Generate a SHA256SUMS in every directory of the repository, each listing every file below it by its path relative to that directory. | [optional] [default to SHA256SUMSENUM_DISABLED]
**Versioned** | Pointer to **bool** | TECH PREVIEW: Whether the repository keeps repository versions. Unversioned repositories store their content directly and do not support publications or version retention. Can only be set on creation. | [optional] [default to true]

## Methods

### NewPatchedfileFileRepository

`func NewPatchedfileFileRepository() *PatchedfileFileRepository`

NewPatchedfileFileRepository instantiates a new PatchedfileFileRepository object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedfileFileRepositoryWithDefaults

`func NewPatchedfileFileRepositoryWithDefaults() *PatchedfileFileRepository`

NewPatchedfileFileRepositoryWithDefaults instantiates a new PatchedfileFileRepository object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPulpLabels

`func (o *PatchedfileFileRepository) GetPulpLabels() map[string]*string`

GetPulpLabels returns the PulpLabels field if non-nil, zero value otherwise.

### GetPulpLabelsOk

`func (o *PatchedfileFileRepository) GetPulpLabelsOk() (*map[string]*string, bool)`

GetPulpLabelsOk returns a tuple with the PulpLabels field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPulpLabels

`func (o *PatchedfileFileRepository) SetPulpLabels(v map[string]*string)`

SetPulpLabels sets PulpLabels field to given value.

### HasPulpLabels

`func (o *PatchedfileFileRepository) HasPulpLabels() bool`

HasPulpLabels returns a boolean if a field has been set.

### GetName

`func (o *PatchedfileFileRepository) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PatchedfileFileRepository) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PatchedfileFileRepository) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *PatchedfileFileRepository) HasName() bool`

HasName returns a boolean if a field has been set.

### GetDescription

`func (o *PatchedfileFileRepository) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PatchedfileFileRepository) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PatchedfileFileRepository) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PatchedfileFileRepository) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *PatchedfileFileRepository) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *PatchedfileFileRepository) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetRetainRepoVersions

`func (o *PatchedfileFileRepository) GetRetainRepoVersions() int64`

GetRetainRepoVersions returns the RetainRepoVersions field if non-nil, zero value otherwise.

### GetRetainRepoVersionsOk

`func (o *PatchedfileFileRepository) GetRetainRepoVersionsOk() (*int64, bool)`

GetRetainRepoVersionsOk returns a tuple with the RetainRepoVersions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRetainRepoVersions

`func (o *PatchedfileFileRepository) SetRetainRepoVersions(v int64)`

SetRetainRepoVersions sets RetainRepoVersions field to given value.

### HasRetainRepoVersions

`func (o *PatchedfileFileRepository) HasRetainRepoVersions() bool`

HasRetainRepoVersions returns a boolean if a field has been set.

### SetRetainRepoVersionsNil

`func (o *PatchedfileFileRepository) SetRetainRepoVersionsNil(b bool)`

 SetRetainRepoVersionsNil sets the value for RetainRepoVersions to be an explicit nil

### UnsetRetainRepoVersions
`func (o *PatchedfileFileRepository) UnsetRetainRepoVersions()`

UnsetRetainRepoVersions ensures that no value is present for RetainRepoVersions, not even an explicit nil
### GetRetainCheckpoints

`func (o *PatchedfileFileRepository) GetRetainCheckpoints() int64`

GetRetainCheckpoints returns the RetainCheckpoints field if non-nil, zero value otherwise.

### GetRetainCheckpointsOk

`func (o *PatchedfileFileRepository) GetRetainCheckpointsOk() (*int64, bool)`

GetRetainCheckpointsOk returns a tuple with the RetainCheckpoints field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRetainCheckpoints

`func (o *PatchedfileFileRepository) SetRetainCheckpoints(v int64)`

SetRetainCheckpoints sets RetainCheckpoints field to given value.

### HasRetainCheckpoints

`func (o *PatchedfileFileRepository) HasRetainCheckpoints() bool`

HasRetainCheckpoints returns a boolean if a field has been set.

### SetRetainCheckpointsNil

`func (o *PatchedfileFileRepository) SetRetainCheckpointsNil(b bool)`

 SetRetainCheckpointsNil sets the value for RetainCheckpoints to be an explicit nil

### UnsetRetainCheckpoints
`func (o *PatchedfileFileRepository) UnsetRetainCheckpoints()`

UnsetRetainCheckpoints ensures that no value is present for RetainCheckpoints, not even an explicit nil
### GetRemote

`func (o *PatchedfileFileRepository) GetRemote() string`

GetRemote returns the Remote field if non-nil, zero value otherwise.

### GetRemoteOk

`func (o *PatchedfileFileRepository) GetRemoteOk() (*string, bool)`

GetRemoteOk returns a tuple with the Remote field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRemote

`func (o *PatchedfileFileRepository) SetRemote(v string)`

SetRemote sets Remote field to given value.

### HasRemote

`func (o *PatchedfileFileRepository) HasRemote() bool`

HasRemote returns a boolean if a field has been set.

### SetRemoteNil

`func (o *PatchedfileFileRepository) SetRemoteNil(b bool)`

 SetRemoteNil sets the value for Remote to be an explicit nil

### UnsetRemote
`func (o *PatchedfileFileRepository) UnsetRemote()`

UnsetRemote ensures that no value is present for Remote, not even an explicit nil
### GetAutopublish

`func (o *PatchedfileFileRepository) GetAutopublish() bool`

GetAutopublish returns the Autopublish field if non-nil, zero value otherwise.

### GetAutopublishOk

`func (o *PatchedfileFileRepository) GetAutopublishOk() (*bool, bool)`

GetAutopublishOk returns a tuple with the Autopublish field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutopublish

`func (o *PatchedfileFileRepository) SetAutopublish(v bool)`

SetAutopublish sets Autopublish field to given value.

### HasAutopublish

`func (o *PatchedfileFileRepository) HasAutopublish() bool`

HasAutopublish returns a boolean if a field has been set.

### GetManifest

`func (o *PatchedfileFileRepository) GetManifest() string`

GetManifest returns the Manifest field if non-nil, zero value otherwise.

### GetManifestOk

`func (o *PatchedfileFileRepository) GetManifestOk() (*string, bool)`

GetManifestOk returns a tuple with the Manifest field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManifest

`func (o *PatchedfileFileRepository) SetManifest(v string)`

SetManifest sets Manifest field to given value.

### HasManifest

`func (o *PatchedfileFileRepository) HasManifest() bool`

HasManifest returns a boolean if a field has been set.

### SetManifestNil

`func (o *PatchedfileFileRepository) SetManifestNil(b bool)`

 SetManifestNil sets the value for Manifest to be an explicit nil

### UnsetManifest
`func (o *PatchedfileFileRepository) UnsetManifest()`

UnsetManifest ensures that no value is present for Manifest, not even an explicit nil
### GetSha256sums

`func (o *PatchedfileFileRepository) GetSha256sums() Sha256sumsEnum`

GetSha256sums returns the Sha256sums field if non-nil, zero value otherwise.

### GetSha256sumsOk

`func (o *PatchedfileFileRepository) GetSha256sumsOk() (*Sha256sumsEnum, bool)`

GetSha256sumsOk returns a tuple with the Sha256sums field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSha256sums

`func (o *PatchedfileFileRepository) SetSha256sums(v Sha256sumsEnum)`

SetSha256sums sets Sha256sums field to given value.

### HasSha256sums

`func (o *PatchedfileFileRepository) HasSha256sums() bool`

HasSha256sums returns a boolean if a field has been set.

### GetVersioned

`func (o *PatchedfileFileRepository) GetVersioned() bool`

GetVersioned returns the Versioned field if non-nil, zero value otherwise.

### GetVersionedOk

`func (o *PatchedfileFileRepository) GetVersionedOk() (*bool, bool)`

GetVersionedOk returns a tuple with the Versioned field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersioned

`func (o *PatchedfileFileRepository) SetVersioned(v bool)`

SetVersioned sets Versioned field to given value.

### HasVersioned

`func (o *PatchedfileFileRepository) HasVersioned() bool`

HasVersioned returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


