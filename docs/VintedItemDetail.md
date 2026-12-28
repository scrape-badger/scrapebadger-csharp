# ScrapeBadger.Model.VintedItemDetail
A single listing with the fields only the detail endpoint carries.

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
**Description** | **string** |  | [optional] 
**CatalogId** | **long?** |  | [optional] 
**Color1** | **string** |  | [optional] 
**Color2** | **string** |  | [optional] 
**PackageSizeId** | **long?** |  | [optional] 
**IsFavourite** | **bool** |  | [optional] [default to false]
**CanBuy** | **bool** |  | [optional] [default to true]
**CanBundle** | **bool** |  | [optional] [default to false]
**CanReserve** | **bool** |  | [optional] [default to false]
**InstantBuy** | **bool** |  | [optional] [default to false]
**IsHidden** | **bool** |  | [optional] [default to false]
**IsReserved** | **bool** |  | [optional] [default to false]
**IsClosed** | **bool** |  | [optional] [default to false]
**Seller** | [**VintedSellerSummary**](VintedSellerSummary.md) |  | [optional] 
**SizeId** | **long?** |  | [optional] 
**StatusId** | **long?** |  | [optional] 
**BrandId** | **long?** |  | [optional] 
**Category** | **List&lt;string&gt;** |  | [optional] 
**UploadDate** | **string** | Vinted&#39;s own &#39;listed&#39; wording, localised and relative (&#39;9 uur geleden&#39;, &#39;Il y a 2 heures&#39;). Some markets render it with no number at all (&#39;godziny&#39;), so it cannot be parsed into a date - - use uploaded_at. | [optional] 
**UploadedAt** | **string** | Approximate absolute upload time, ISO 8601 UTC (e.g. &#39;2026-09-23T11:28:44Z&#39;), derived from the earliest photo Vinted timestamps, since the listing itself carries no creation time. It is approximate in both directions: replacing a photo after listing moves it later, and a photo uploaded before publishing can predate the listing by about 30 minutes. Null when Vinted stamps no photo. Item detail only - - search and image search responses carry no photo timestamps. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

