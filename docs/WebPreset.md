# ScrapeBadger.Model.WebPreset
A host's preset.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Host** | **string** | The host the preset is for. | 
**Mode** | **string** | none: no preset. recommended: your own parameters win over it. enforced: the settings in locked always apply. | 
**Locked** | **List&lt;WebPreset.LockedEnum&gt;** | The groups of settings a request cannot change on this host. | 
**Preset** | [**WebPresetSettings**](WebPresetSettings.md) | The recommended settings, or null when there is no preset. | 
**Rendering** | [**WebPresetSettings**](WebPresetSettings.md) | What a request that renders runs on instead, on a host whose preset is a plain request; null when nothing special is known. | [optional] 
**SuccessRate** | **double?** | Share of recent requests with this preset that returned the page (0 to 1), or null when there were too few. | 
**Requests** | **long** | How many recent requests success_rate is over; 0 when it is null. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

