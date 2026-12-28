# ScrapeBadger.Model.ExtractRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Url** | **string** | The page to fetch. | 
**WaitFor** | **string** | CSS selector to wait for before capturing (browser render). | [optional] 
**Country** | **string** | Proxy exit country (ISO code). | [optional] 
**ProxyTier** | **string** | Proxy pool: simple, premium or ultra. | [optional] [default to ProxyTierEnum.Simple]
**ExtractRules** | **Dictionary&lt;string, Object&gt;** | Field -&gt; CSS/XPath selector, e.g. {\&quot;title\&quot;: \&quot;h1\&quot;, \&quot;links\&quot;: {\&quot;selector\&quot;: \&quot;a::attr(href)\&quot;, \&quot;all\&quot;: true}}. A selector starting with \&quot;/\&quot; or \&quot;(\&quot; is XPath. | [optional] 
**AiExtractRules** | **Dictionary&lt;string, string&gt;** | Field -&gt; description for the AI, e.g. {\&quot;price\&quot;: \&quot;product price\&quot;}. | [optional] 
**AiQuery** | **string** | Freeform question about the page. | [optional] 
**RenderJs** | **bool** | Render the page in a browser first. | [optional] [default to false]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

