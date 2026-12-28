# ScrapeBadger.Model.ChatGPTBrandVisibilityRequest
The prompt and the brand to look for.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Prompt** | **string** | The prompt to ask ChatGPT. | 
**Brand** | **string** | Brand name to look for in the answer. | 
**Domain** | **string** | Brand domain, for citation matching. | [optional] 
**Aliases** | **List&lt;string&gt;** | Other names of the brand to count as mentions. | [optional] 
**Competitors** | **List&lt;string&gt;** | Competitor brand names to compare with. | [optional] 
**Country** | **string** | ISO-3166 alpha-2 country to ask from. | [optional] 
**WebSearch** | **string** | auto | force | off | [optional] [default to "force"]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

