# ScrapeBadger.Model.GitHubProfileResponse
Unwrapped profile response, with mode-specific public sections.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Profile** | [**GitHubProfile**](GitHubProfile.md) |  | 
**PinnedRepositories** | [**List&lt;GitHubRepository&gt;**](GitHubRepository.md) |  | [optional] 
**PopularRepositories** | [**List&lt;GitHubRepository&gt;**](GitHubRepository.md) |  | [optional] 
**Readme** | [**GitHubReadme**](GitHubReadme.md) |  | [optional] 
**Organizations** | [**List&lt;GitHubAccountPreview&gt;**](GitHubAccountPreview.md) |  | [optional] 
**Sponsors** | [**List&lt;GitHubAccountPreview&gt;**](GitHubAccountPreview.md) |  | [optional] 
**Sponsoring** | [**List&lt;GitHubAccountPreview&gt;**](GitHubAccountPreview.md) |  | [optional] 
**AdditionalSponsorsCount** | **long?** |  | [optional] 
**AdditionalSponsoringCount** | **long?** |  | [optional] 
**Achievements** | [**List&lt;GitHubAchievement&gt;**](GitHubAchievement.md) |  | [optional] 
**Highlights** | [**List&lt;GitHubTextLink&gt;**](GitHubTextLink.md) |  | [optional] 
**Contributions** | [**GitHubContributions**](GitHubContributions.md) | Public user overview only; omitted for organizations and other tabs. | [optional] 
**Repositories** | [**List&lt;GitHubRepository&gt;**](GitHubRepository.md) |  | [optional] 
**StarredRepositories** | [**List&lt;GitHubRepository&gt;**](GitHubRepository.md) |  | [optional] 
**StarLists** | [**List&lt;GitHubNamedLink&gt;**](GitHubNamedLink.md) |  | [optional] 
**Pagination** | [**GitHubPagination**](GitHubPagination.md) |  | [optional] 
**TopLanguages** | [**List&lt;GitHubLanguage&gt;**](GitHubLanguage.md) |  | [optional] 
**Topics** | **List&lt;string&gt;** |  | [optional] 
**People** | [**List&lt;GitHubAccountPreview&gt;**](GitHubAccountPreview.md) |  | [optional] 
**VerifiedDomains** | **List&lt;string&gt;** |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

