# ScrapeBadger.Model.CopilotBrandVisibilityRequest
The prompt and the brand to look for.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Prompt** | **string** | The prompt to ask Copilot. | 
**Brand** | **string** | Brand name to look for in the answer. | 
**Domain** | **string** | Brand domain, for citation matching. | [optional] 
**Aliases** | **List&lt;string&gt;** | Other names of the brand to count as mentions. | [optional] 
**Competitors** | **List&lt;string&gt;** | Competitor brand names to compare with. | [optional] 
**Country** | **string** | ISO-3166 alpha-2 country to ask from, e.g. &#39;JP&#39;, &#39;US&#39;, &#39;KR&#39;. Also selects the initial Bing market unless you specify one. | [optional] 
**Market** | **string** | Initial Bing market, e.g. &#39;ja-JP&#39;. If Bing&#39;s regional page is missing, Copilot may retry in the same language on the US market. Check the returned &#x60;market&#x60;. Set &#x60;country&#x60;, &#x60;market&#x60; and &#x60;strict_country&#x3D;true&#x60; to require an exact market. | [optional] 
**StrictCountry** | **bool** | Keep the request in the specified &#x60;country&#x60; (required). Set &#x60;market&#x60; too to require both. An unavailable country returns an unbilled 503 &#x60;country_unavailable&#x60;. | [optional] [default to false]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

