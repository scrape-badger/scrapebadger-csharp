# ScrapeBadger.Model.Business

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Trustpilot business unit id. | 
**Name** | **string** |  | 
**Domain** | **string** | The name to pass to the other endpoints. | 
**TrustpilotUrl** | **string** |  | 
**WebsiteUrl** | **string** |  | [optional] 
**LogoUrl** | **string** |  | [optional] 
**TrustScore** | **decimal?** |  | [optional] 
**Stars** | **decimal?** |  | [optional] 
**ReviewCount** | **int** |  | 
**ReviewCountLast12Months** | **int?** |  | [optional] 
**RatingDistribution** | [**RatingDistribution**](RatingDistribution.md) |  | [optional] 
**Categories** | [**List&lt;Category&gt;**](Category.md) |  | 
**CategoryPath** | [**List&lt;CategoryLevel&gt;**](CategoryLevel.md) | The primary category&#39;s path, top level first. | 
**CountryCode** | **string** |  | [optional] 
**IsClaimed** | **bool** |  | 
**ClaimedAt** | **string** |  | [optional] 
**IsClosed** | **bool** |  | 
**IsTemporarilyClosed** | **bool** |  | 
**IsCollectingReviews** | **bool** |  | 
**Verification** | [**Verification**](Verification.md) |  | 
**ReplyBehavior** | [**ReplyBehavior**](ReplyBehavior.md) |  | [optional] 
**Contact** | [**Contact**](Contact.md) |  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

