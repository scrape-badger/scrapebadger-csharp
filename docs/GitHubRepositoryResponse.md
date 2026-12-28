# ScrapeBadger.Model.GitHubRepositoryResponse
Default-branch repository detail and native website sections.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Repository** | [**GitHubRepositoryIdentity**](GitHubRepositoryIdentity.md) |  | 
**LatestCommit** | [**GitHubLatestCommit**](GitHubLatestCommit.md) |  | [optional] 
**Readme** | [**GitHubRepositoryReadme**](GitHubRepositoryReadme.md) |  | [optional] 
**Files** | [**List&lt;GitHubRepositoryFile&gt;**](GitHubRepositoryFile.md) |  | [optional] 
**Languages** | [**List&lt;GitHubRepositoryLanguage&gt;**](GitHubRepositoryLanguage.md) |  | [optional] 
**LatestRelease** | [**GitHubRepositoryRelease**](GitHubRepositoryRelease.md) |  | [optional] 
**Contributors** | [**List&lt;GitHubRepositoryAccount&gt;**](GitHubRepositoryAccount.md) |  | [optional] 
**ContributorsTruncated** | **bool?** |  | [optional] 
**Dependents** | [**List&lt;GitHubRepositoryAccount&gt;**](GitHubRepositoryAccount.md) | Dependent owner account preview; not a repository or dependency tree. | [optional] 
**DependentsTruncated** | **bool?** |  | [optional] 
**Funding** | [**GitHubRepositoryFunding**](GitHubRepositoryFunding.md) |  | [optional] 
**CommunityFiles** | [**List&lt;GitHubCommunityFile&gt;**](GitHubCommunityFile.md) |  | [optional] 
**MetadataAvailable** | **bool?** | Whether supplemental public REST metadata was available. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

