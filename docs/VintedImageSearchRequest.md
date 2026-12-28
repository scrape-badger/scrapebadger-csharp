# ScrapeBadger.Model.VintedImageSearchRequest
Search by exactly one public image URL or base64-encoded image.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ImageUrl** | **string** | Public HTTP(S) image URL. Supply exactly one of image_url or image_base64. | [optional] 
**ImageBase64** | **string** | JPEG, PNG or WebP, at most 5 MiB decoded. Bare base64 or a data:image/...;base64 URL. | [optional] 
**Market** | **string** | Vinted market code; uk aliases gb | [optional] [default to "fr"]
**Page** | **long** |  | [optional] [default to 1]
**PerPage** | **long** |  | [optional] [default to 20]
**PriceFrom** | **double?** |  | [optional] 
**PriceTo** | **double?** |  | [optional] 
**BrandIds** | **string** | Comma-separated brand IDs | [optional] 
**CatalogIds** | **string** | Comma-separated category IDs | [optional] 
**ColorIds** | **string** | Comma-separated color IDs | [optional] 
**SizeIds** | **string** | Comma-separated size IDs | [optional] 
**MaterialIds** | **string** | Comma-separated material IDs | [optional] 
**StatusIds** | **string** | Comma-separated condition IDs | [optional] 
**Time** | **long?** | Pagination time from the preceding page | [optional] 
**SearchSessionId** | **string** | Reuse across pages of one search | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

