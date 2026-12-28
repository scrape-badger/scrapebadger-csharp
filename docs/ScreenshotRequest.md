# ScrapeBadger.Model.ScreenshotRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Url** | **string** | The page to fetch. | 
**WaitFor** | **string** | CSS selector to wait for before capturing (browser render). | [optional] 
**Country** | **string** | Proxy exit country (ISO code). | [optional] 
**ProxyTier** | **string** | Proxy pool: simple, premium or ultra. | [optional] [default to ProxyTierEnum.Simple]
**FullPage** | **bool** | Capture the whole scrollable page instead of the viewport. | [optional] [default to false]
**Width** | **long?** | Viewport width in pixels. | [optional] 
**Height** | **long?** | Viewport height in pixels. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

