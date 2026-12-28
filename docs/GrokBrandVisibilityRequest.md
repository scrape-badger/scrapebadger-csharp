# ScrapeBadger.Model.GrokBrandVisibilityRequest
The prompt and the brand to look for.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Prompt** | **string** | Buyer or category prompt to send to Grok. | 
**Brand** | **string** | Brand name to measure. | 
**Competitors** | **List&lt;string&gt;** | Competitor brand names. | [optional] 
**BrandDomain** | **string** | Brand domain for citation rank. | [optional] 
**Mode** | **string** | Assistant mode: auto (answers in fast mode), fast, or expert. expert can answer 503 (not billed) asking you to retry with mode&#x3D;fast. | [optional] [default to "auto"]
**WebSearch** | **string** | Web and X search mode. | [optional] [default to "force"]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

