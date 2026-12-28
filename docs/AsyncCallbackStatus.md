# ScrapeBadger.Model.AsyncCallbackStatus
Webhook delivery state of a call submitted with a callback URL.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RequestId** | **string** |  | 
**State** | **string** | &#x60;pending&#x60;: the call is still running. &#x60;delivering&#x60;: an attempt is under way or the next retry is due at &#x60;next_attempt_at&#x60;. &#x60;delivered&#x60;: the endpoint answered 2xx. &#x60;failed&#x60;: every attempt failed, a final status (not 408/429/5xx) came back, or a gateway restart interrupted the delivery (&#x60;last_error&#x60; \&quot;interrupted (gateway restart)\&quot;). | 
**Attempts** | **long** |  | 
**LastStatus** | **long?** | HTTP status of the last attempt. | [optional] 
**LastError** | **string** | Short error class of the last attempt, e.g. &#x60;HTTP 503&#x60;, &#x60;timeout&#x60;. | [optional] 
**NextAttemptAt** | **long?** | Unix time of the next retry. | [optional] 
**DeliveredAt** | **long?** | Unix time. | [optional] 
**CallbackHost** | **string** | Host of the callback URL only (never its path or query). | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

