# ScrapeBadger.Model.VintedItemSummary
An item as search, image search and wardrobe listings return it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **long** |  | 
**Title** | **string** |  | 
**Price** | [**VintedPrice**](VintedPrice.md) |  | 
**BrandTitle** | **string** |  | [optional] 
**DisplayTitle** | **string** |  | [optional] 
**DisplaySubtitle** | **string** |  | [optional] 
**SizeTitle** | **string** |  | [optional] 
**Status** | **string** |  | [optional] 
**Url** | **string** |  | 
**Path** | **string** |  | [optional] 
**IsVisible** | **bool** |  | [optional] [default to true]
**Promoted** | **bool** |  | [optional] [default to false]
**FavouriteCount** | **long** |  | [optional] [default to 0]
**ViewCount** | **long** |  | [optional] [default to 0]
**ServiceFee** | **string** |  | [optional] 
**TotalItemPrice** | **string** |  | [optional] 
**ContentSource** | **string** |  | [optional] 
**SellerCountryCode** | **string** | Physical country of the seller, ISO-2 upper-case. Populated only when a search requests seller-country enrichment via the seller_country filter. | [optional] 
**SimilarityScore** | **double?** | Visual similarity to the query image, on Vinted&#39;s own scale, which has no fixed range and can change without notice. Use it only to rank items within the same response, never against a fixed threshold or across responses. Set only by search_by_image, and only when Vinted ranks the call; null otherwise, which says nothing about the item. | [optional] 
**User** | [**VintedUserSummary**](VintedUserSummary.md) |  | [optional] 
**Photo** | [**VintedPhoto**](VintedPhoto.md) |  | [optional] 
**Photos** | [**List&lt;VintedPhoto&gt;**](VintedPhoto.md) |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

