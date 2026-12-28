# ScrapeBadger.Model.AutoScout24Listing
Public data on a search card; nullable fields are absent from some cards.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**CrossReferenceId** | **string** |  | [optional] 
**Position** | **long** |  | 
**Title** | **string** |  | 
**Url** | **string** |  | 
**Images** | **List&lt;string&gt;** |  | [optional] 
**OnlinePurchaseImages** | **List&lt;string&gt;** |  | [optional] 
**Price** | **double?** |  | [optional] 
**Currency** | **string** |  | [optional] [default to "EUR"]
**PriceFormatted** | **string** |  | [optional] 
**PriceEvaluation** | **long?** |  | [optional] 
**PriceEvaluationEnabled** | **bool?** |  | [optional] 
**PriceDetails** | **Dictionary&lt;string, Object&gt;** |  | [optional] 
**OldPriceFormatted** | **string** |  | [optional] 
**IsSuperDeal** | **bool?** |  | [optional] 
**IsConditionalPrice** | **bool?** |  | [optional] 
**VatLabelRequired** | **bool?** |  | [optional] 
**Make** | **string** |  | [optional] 
**Model** | **string** |  | [optional] 
**ModelId** | **long?** |  | [optional] 
**ModelGroup** | **string** |  | [optional] 
**Variant** | **string** |  | [optional] 
**MotorType** | **string** |  | [optional] 
**VarVersion** | **string** |  | [optional] 
**Subtitle** | **string** |  | [optional] 
**ArticleType** | **string** |  | [optional] 
**OfferType** | **string** |  | [optional] 
**Fuel** | **string** |  | [optional] 
**FuelType** | **string** |  | [optional] 
**Transmission** | **string** |  | [optional] 
**MileageKm** | **long?** |  | [optional] 
**FirstRegistration** | **string** | Month precision, YYYY-MM; no invented day. | [optional] 
**RegistrationYear** | **long?** |  | [optional] 
**RegistrationMonth** | **long?** |  | [optional] 
**PowerKw** | **double?** |  | [optional] 
**PowerHp** | **double?** |  | [optional] 
**DisplacementCc** | **long?** |  | [optional] 
**IsDamaged** | **bool?** |  | [optional] 
**AvailableNow** | **bool?** |  | [optional] 
**AvailableAt** | **string** |  | [optional] 
**AvailableUtc** | **double?** |  | [optional] 
**AvailabilityInDays** | **long?** |  | [optional] 
**Location** | **Dictionary&lt;string, Object&gt;** |  | [optional] 
**Seller** | **Dictionary&lt;string, Object&gt;** |  | [optional] 
**Rating** | **double?** |  | [optional] 
**RatingCount** | **long?** |  | [optional] 
**RatingsEnabled** | **bool?** |  | [optional] 
**Leasing** | **Dictionary&lt;string, Object&gt;** |  | [optional] 
**Seals** | **List&lt;Dictionary&lt;string, Object&gt;&gt;** |  | [optional] 
**OnlinePurchase** | **Dictionary&lt;string, Object&gt;** |  | [optional] 
**ElectricVehicleBanner** | **Dictionary&lt;string, Object&gt;** |  | [optional] 
**IsDeliverable** | **bool?** |  | [optional] 
**HasVideo** | **bool?** |  | [optional] 
**Has360Image** | **bool?** |  | [optional] 
**InterestLevel** | **string** |  | [optional] 
**IsTrending** | **bool?** |  | [optional] 
**AdTier** | **string** |  | [optional] 
**ResultType** | **string** |  | [optional] 
**ResultSection** | **string** |  | [optional] 
**SpecialConditions** | **List&lt;Object&gt;** |  | [optional] 
**VehicleDetails** | **List&lt;Dictionary&lt;string, Object&gt;&gt;** |  | [optional] 
**WltpValues** | **List&lt;string&gt;** |  | [optional] 
**Vehicle** | **Dictionary&lt;string, Object&gt;** | Additional native vehicle attributes, including localized labels. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

