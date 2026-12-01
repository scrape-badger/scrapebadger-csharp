# ScrapeBadger.Model.BraveSearchResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Query** | **string** |  | 
**Country** | **string** |  | 
**UiLanguage** | **string** |  | 
**SafeSearch** | **string** |  | 
**ResultCount** | **int** |  | 
**Results** | [**List&lt;BraveResult&gt;**](BraveResult.md) |  | 
**QueryInfo** | **Dictionary&lt;string, Object&gt;** | How Brave read the query (original and altered query, spellcheck, related queries, operators, safesearch) and the &#x60;applied_preferences&#x60;. | 
**SourceUrl** | **string** | The Brave Search results page for the same request. | 
**FetchedAt** | **string** |  | 
**FetchedUtc** | **decimal** |  | 
**Page** | **int** |  | 
**HasNext** | **bool** |  | 
**NextPage** | [**NextPage**](NextPage.md) |  | [optional] 
**Faq** | **List&lt;Dictionary&lt;string, Object&gt;&gt;** |  | [optional] 
**Discussions** | [**List&lt;BraveResult&gt;**](BraveResult.md) |  | [optional] 
**Videos** | [**List&lt;BraveResult&gt;**](BraveResult.md) |  | [optional] 
**News** | [**List&lt;BraveResult&gt;**](BraveResult.md) |  | [optional] 
**Images** | [**List&lt;BraveResult&gt;**](BraveResult.md) |  | [optional] 
**RelatedSearches** | **List&lt;Dictionary&lt;string, string&gt;&gt;** |  | [optional] 
**RichBlocks** | **Dictionary&lt;string, Object&gt;** |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

