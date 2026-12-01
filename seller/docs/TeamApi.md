# \TeamApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateTeamAccept**](TeamApi.md#CreateTeamAccept) | **Post** /v1/team/accept | Accept a team invitation by the raw token from its link.
[**CreateTeamInvite**](TeamApi.md#CreateTeamInvite) | **Post** /v1/team/invites | Invite someone to one or more stores, each with its permissions; returns the one-time accept URL.
[**CreateTeamInvite2**](TeamApi.md#CreateTeamInvite2) | **Post** /v1/team/invite | Issue a team invitation; returns the one-time accept URL (nothing is emailed).
[**CreateTeamLeave**](TeamApi.md#CreateTeamLeave) | **Post** /v1/team/leave | Leave every team this user is currently a member of.
[**CreateTeamMemberStore**](TeamApi.md#CreateTeamMemberStore) | **Post** /v1/team/members/{id}/stores | Add a team member to a store with its permissions.
[**CreateTeamRevoke**](TeamApi.md#CreateTeamRevoke) | **Post** /v1/team/revoke | Revoke a pending invite OR an active team member.
[**CreateTeamRole**](TeamApi.md#CreateTeamRole) | **Post** /v1/team/roles | Save a custom team role: a name and the store permissions it holds.
[**DeleteTeamMemberStore**](TeamApi.md#DeleteTeamMemberStore) | **Delete** /v1/team/members/{id}/stores/{store} | Remove a team member from one store (their other stores stay).
[**DeleteTeamRole**](TeamApi.md#DeleteTeamRole) | **Delete** /v1/team/roles/{id} | Delete a saved team role; grants following it keep what they hold, as custom grants.
[**GetAssignee**](TeamApi.md#GetAssignee) | **Get** /v1/assignees | The teammates work can be assigned to (active seats; isMe marks yours).
[**GetTeam**](TeamApi.md#GetTeam) | **Get** /v1/team | List pending team invitations + active members.
[**GetTeamAlertRouting**](TeamApi.md#GetTeamAlertRouting) | **Get** /v1/team/alert-routing | Who gets each alert group of a store: the owner, routed teammates, and the teammates&#39; channels.
[**GetTeamMember**](TeamApi.md#GetTeamMember) | **Get** /v1/team/members/{id} | One team member: added, last active and the stores they staff.
[**GetTeamMemberGovernance**](TeamApi.md#GetTeamMemberGovernance) | **Get** /v1/team/members/{id}/governance | A teammate&#39;s access window (end date) and working hours.
[**GetTeamMemberStore**](TeamApi.md#GetTeamMemberStore) | **Get** /v1/team/members/{id}/stores/{store} | A member&#39;s permissions and limits in one store (&#x60;all&#x60; &#x3D; all current and future stores).
[**GetTeamRole**](TeamApi.md#GetTeamRole) | **Get** /v1/team/roles/{id} | One saved team role with the store grants following it.
[**GetTeamSecurity**](TeamApi.md#GetTeamSecurity) | **Get** /v1/team/security | The team&#39;s two-step sign-in rule, with which teammates have a second factor.
[**ListTeamInvites**](TeamApi.md#ListTeamInvites) | **Get** /v1/team/invites | List team invitations with the stores each adds the person to.
[**ListTeamMembers**](TeamApi.md#ListTeamMembers) | **Get** /v1/team/members | List team members with the stores each staffs (search, store, preset, permission, status, last active).
[**ListTeamRoles**](TeamApi.md#ListTeamRoles) | **Get** /v1/team/roles | List the saved custom team roles, each with how many store grants follow it.
[**ListTeamStores**](TeamApi.md#ListTeamStores) | **Get** /v1/team/stores | The stores whose team you may see, invite to and manage.
[**UpdateTeam**](TeamApi.md#UpdateTeam) | **Patch** /v1/team/{memberId} | Update a team member&#39;s scopes (owner only).
[**UpdateTeamAlertRouting**](TeamApi.md#UpdateTeamAlertRouting) | **Patch** /v1/team/alert-routing | Set who gets one alert group&#39;s alerts in a store (teammates, the owner, channels).
[**UpdateTeamMemberGovernance**](TeamApi.md#UpdateTeamMemberGovernance) | **Patch** /v1/team/members/{id}/governance | Set or clear a teammate&#39;s access window (end date) and working hours.
[**UpdateTeamMemberStore**](TeamApi.md#UpdateTeamMemberStore) | **Put** /v1/team/members/{id}/stores/{store} | Set a member&#39;s permissions and limits in one store.
[**UpdateTeamRole**](TeamApi.md#UpdateTeamRole) | **Patch** /v1/team/roles/{id} | Change a saved team role; a permission change reaches every store grant following it.
[**UpdateTeamSecurity**](TeamApi.md#UpdateTeamSecurity) | **Patch** /v1/team/security | Require (or stop requiring) two-step sign-in of every teammate.



## CreateTeamAccept

> CreateTeamAcceptResponse CreateTeamAccept(ctx).TokenObject(tokenObject).Execute()

Accept a team invitation by the raw token from its link.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    tokenObject := *openapiclient.NewTokenObject("Token_example") // TokenObject | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TeamApi.CreateTeamAccept(context.Background()).TokenObject(tokenObject).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TeamApi.CreateTeamAccept``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateTeamAccept`: CreateTeamAcceptResponse
    fmt.Fprintf(os.Stdout, "Response from `TeamApi.CreateTeamAccept`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateTeamAcceptRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **tokenObject** | **TokenObject** |  | 

### Return type

**CreateTeamAcceptResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateTeamInvite

> CreateTeamInviteResponse CreateTeamInvite(ctx).CreateTeamInviteRequest(createTeamInviteRequest).Execute()

Invite someone to one or more stores, each with its permissions; returns the one-time accept URL.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createTeamInviteRequest := *openapiclient.NewCreateTeamInviteRequest("InviteeEmail_example", []openapiclient.CreateTeamMemberStoreRequest{*openapiclient.NewCreateTeamMemberStoreRequest("Store_example")}) // CreateTeamInviteRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TeamApi.CreateTeamInvite(context.Background()).CreateTeamInviteRequest(createTeamInviteRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TeamApi.CreateTeamInvite``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateTeamInvite`: CreateTeamInviteResponse
    fmt.Fprintf(os.Stdout, "Response from `TeamApi.CreateTeamInvite`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateTeamInviteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createTeamInviteRequest** | **CreateTeamInviteRequest** |  | 

### Return type

**CreateTeamInviteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateTeamInvite2

> CreateTeamInvite2Response CreateTeamInvite2(ctx).CreateTeamInvite2Request(createTeamInvite2Request).Execute()

Issue a team invitation; returns the one-time accept URL (nothing is emailed).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createTeamInvite2Request := *openapiclient.NewCreateTeamInvite2Request("InviteeEmail_example", []string{"Scopes_example"}) // CreateTeamInvite2Request | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TeamApi.CreateTeamInvite2(context.Background()).CreateTeamInvite2Request(createTeamInvite2Request).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TeamApi.CreateTeamInvite2``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateTeamInvite2`: CreateTeamInvite2Response
    fmt.Fprintf(os.Stdout, "Response from `TeamApi.CreateTeamInvite2`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateTeamInvite2Request struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createTeamInvite2Request** | **CreateTeamInvite2Request** |  | 

### Return type

**CreateTeamInvite2Response**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateTeamLeave

> CreateTeamLeaveResponse CreateTeamLeave(ctx).Execute()

Leave every team this user is currently a member of.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TeamApi.CreateTeamLeave(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TeamApi.CreateTeamLeave``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateTeamLeave`: CreateTeamLeaveResponse
    fmt.Fprintf(os.Stdout, "Response from `TeamApi.CreateTeamLeave`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreateTeamLeaveRequest struct via the builder pattern


### Return type

**CreateTeamLeaveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateTeamMemberStore

> TeamMemberStoreResponse CreateTeamMemberStore(ctx, id).CreateTeamMemberStoreRequest(createTeamMemberStoreRequest).Execute()

Add a team member to a store with its permissions.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    id := "id_example" // string | 
    createTeamMemberStoreRequest := *openapiclient.NewCreateTeamMemberStoreRequest("Store_example") // CreateTeamMemberStoreRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TeamApi.CreateTeamMemberStore(context.Background(), id).CreateTeamMemberStoreRequest(createTeamMemberStoreRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TeamApi.CreateTeamMemberStore``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateTeamMemberStore`: TeamMemberStoreResponse
    fmt.Fprintf(os.Stdout, "Response from `TeamApi.CreateTeamMemberStore`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateTeamMemberStoreRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createTeamMemberStoreRequest** | **CreateTeamMemberStoreRequest** |  | 

### Return type

**TeamMemberStoreResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateTeamRevoke

> CreateTeamRevokeResponse CreateTeamRevoke(ctx).CreateTeamRevokeRequest(createTeamRevokeRequest).Execute()

Revoke a pending invite OR an active team member.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createTeamRevokeRequest := *openapiclient.NewCreateTeamRevokeRequest() // CreateTeamRevokeRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TeamApi.CreateTeamRevoke(context.Background()).CreateTeamRevokeRequest(createTeamRevokeRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TeamApi.CreateTeamRevoke``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateTeamRevoke`: CreateTeamRevokeResponse
    fmt.Fprintf(os.Stdout, "Response from `TeamApi.CreateTeamRevoke`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateTeamRevokeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createTeamRevokeRequest** | **CreateTeamRevokeRequest** |  | 

### Return type

**CreateTeamRevokeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateTeamRole

> CreateTeamRoleResponse CreateTeamRole(ctx).CreateTeamRoleRequest(createTeamRoleRequest).Execute()

Save a custom team role: a name and the store permissions it holds.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createTeamRoleRequest := *openapiclient.NewCreateTeamRoleRequest("Name_example", []string{"Permissions_example"}) // CreateTeamRoleRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TeamApi.CreateTeamRole(context.Background()).CreateTeamRoleRequest(createTeamRoleRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TeamApi.CreateTeamRole``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateTeamRole`: CreateTeamRoleResponse
    fmt.Fprintf(os.Stdout, "Response from `TeamApi.CreateTeamRole`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateTeamRoleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createTeamRoleRequest** | **CreateTeamRoleRequest** |  | 

### Return type

**CreateTeamRoleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteTeamMemberStore

> DeleteLiveClipResponse DeleteTeamMemberStore(ctx, id, store).Execute()

Remove a team member from one store (their other stores stay).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    id := "id_example" // string | 
    store := "store_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TeamApi.DeleteTeamMemberStore(context.Background(), id, store).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TeamApi.DeleteTeamMemberStore``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteTeamMemberStore`: DeleteLiveClipResponse
    fmt.Fprintf(os.Stdout, "Response from `TeamApi.DeleteTeamMemberStore`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 
**store** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteTeamMemberStoreRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

**DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteTeamRole

> DeleteTeamRoleResponse DeleteTeamRole(ctx, id).Execute()

Delete a saved team role; grants following it keep what they hold, as custom grants.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    id := "id_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TeamApi.DeleteTeamRole(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TeamApi.DeleteTeamRole``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteTeamRole`: DeleteTeamRoleResponse
    fmt.Fprintf(os.Stdout, "Response from `TeamApi.DeleteTeamRole`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteTeamRoleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**DeleteTeamRoleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetAssignee

> GetAssigneeResponse GetAssignee(ctx).Execute()

The teammates work can be assigned to (active seats; isMe marks yours).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TeamApi.GetAssignee(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TeamApi.GetAssignee``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetAssignee`: GetAssigneeResponse
    fmt.Fprintf(os.Stdout, "Response from `TeamApi.GetAssignee`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetAssigneeRequest struct via the builder pattern


### Return type

**GetAssigneeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetTeam

> GetTeamResponse GetTeam(ctx).Execute()

List pending team invitations + active members.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TeamApi.GetTeam(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TeamApi.GetTeam``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetTeam`: GetTeamResponse
    fmt.Fprintf(os.Stdout, "Response from `TeamApi.GetTeam`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetTeamRequest struct via the builder pattern


### Return type

**GetTeamResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetTeamAlertRouting

> GetTeamAlertRoutingResponse GetTeamAlertRouting(ctx).StorefrontId(storefrontId).Execute()

Who gets each alert group of a store: the owner, routed teammates, and the teammates' channels.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    storefrontId := "storefrontId_example" // string |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TeamApi.GetTeamAlertRouting(context.Background()).StorefrontId(storefrontId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TeamApi.GetTeamAlertRouting``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetTeamAlertRouting`: GetTeamAlertRoutingResponse
    fmt.Fprintf(os.Stdout, "Response from `TeamApi.GetTeamAlertRouting`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetTeamAlertRoutingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefrontId** | **string** |  | 

### Return type

**GetTeamAlertRoutingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetTeamMember

> GetTeamMemberResponse GetTeamMember(ctx, id).Execute()

One team member: added, last active and the stores they staff.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    id := "id_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TeamApi.GetTeamMember(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TeamApi.GetTeamMember``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetTeamMember`: GetTeamMemberResponse
    fmt.Fprintf(os.Stdout, "Response from `TeamApi.GetTeamMember`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetTeamMemberRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetTeamMemberResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetTeamMemberGovernance

> GetTeamMemberGovernanceResponse GetTeamMemberGovernance(ctx, id).Execute()

A teammate's access window (end date) and working hours.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    id := "id_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TeamApi.GetTeamMemberGovernance(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TeamApi.GetTeamMemberGovernance``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetTeamMemberGovernance`: GetTeamMemberGovernanceResponse
    fmt.Fprintf(os.Stdout, "Response from `TeamApi.GetTeamMemberGovernance`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetTeamMemberGovernanceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetTeamMemberGovernanceResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetTeamMemberStore

> TeamMemberStoreResponse GetTeamMemberStore(ctx, id, store).Execute()

A member's permissions and limits in one store (`all` = all current and future stores).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    id := "id_example" // string | 
    store := "store_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TeamApi.GetTeamMemberStore(context.Background(), id, store).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TeamApi.GetTeamMemberStore``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetTeamMemberStore`: TeamMemberStoreResponse
    fmt.Fprintf(os.Stdout, "Response from `TeamApi.GetTeamMemberStore`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 
**store** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetTeamMemberStoreRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

**TeamMemberStoreResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetTeamRole

> GetTeamRoleResponse GetTeamRole(ctx, id).Execute()

One saved team role with the store grants following it.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    id := "id_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TeamApi.GetTeamRole(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TeamApi.GetTeamRole``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetTeamRole`: GetTeamRoleResponse
    fmt.Fprintf(os.Stdout, "Response from `TeamApi.GetTeamRole`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetTeamRoleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetTeamRoleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetTeamSecurity

> GetTeamSecurityResponse GetTeamSecurity(ctx).Execute()

The team's two-step sign-in rule, with which teammates have a second factor.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TeamApi.GetTeamSecurity(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TeamApi.GetTeamSecurity``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetTeamSecurity`: GetTeamSecurityResponse
    fmt.Fprintf(os.Stdout, "Response from `TeamApi.GetTeamSecurity`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetTeamSecurityRequest struct via the builder pattern


### Return type

**GetTeamSecurityResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListTeamInvites

> ListTeamInvitesResponse ListTeamInvites(ctx).Store(store).Status(status).Sort(sort).Q(q).Page(page).PageSize(pageSize).Execute()

List team invitations with the stores each adds the person to.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    store := "store_example" // string |  (optional)
    status := "status_example" // string |  (optional)
    sort := "sort_example" // string |  (optional)
    q := "q_example" // string |  (optional)
    page := float32(8.14) // float32 |  (optional)
    pageSize := float32(8.14) // float32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TeamApi.ListTeamInvites(context.Background()).Store(store).Status(status).Sort(sort).Q(q).Page(page).PageSize(pageSize).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TeamApi.ListTeamInvites``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListTeamInvites`: ListTeamInvitesResponse
    fmt.Fprintf(os.Stdout, "Response from `TeamApi.ListTeamInvites`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListTeamInvitesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store** | **string** |  | 
 **status** | **string** |  | 
 **sort** | **string** |  | 
 **q** | **string** |  | 
 **page** | **float32** |  | 
 **pageSize** | **float32** |  | 

### Return type

**ListTeamInvitesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListTeamMembers

> ListTeamMembersResponse ListTeamMembers(ctx).Store(store).Role(role).Permission(permission).Status(status).LastActive(lastActive).Sort(sort).Q(q).Page(page).PageSize(pageSize).Execute()

List team members with the stores each staffs (search, store, preset, permission, status, last active).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    store := "store_example" // string | A store id, or 'all' (members holding the all-stores entry). (optional)
    role := "role_example" // string | A preset id (viewer…admin), 'custom', the account role 'account_admin', or `role:<id>` (a saved team role's followers). (optional)
    permission := "permission_example" // string |  (optional)
    status := "status_example" // string | active = reaches at least one store; no_stores = a seat with no store yet. (optional)
    lastActive := "lastActive_example" // string |  (optional)
    sort := "sort_example" // string |  (optional)
    q := "q_example" // string |  (optional)
    page := float32(8.14) // float32 |  (optional)
    pageSize := float32(8.14) // float32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TeamApi.ListTeamMembers(context.Background()).Store(store).Role(role).Permission(permission).Status(status).LastActive(lastActive).Sort(sort).Q(q).Page(page).PageSize(pageSize).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TeamApi.ListTeamMembers``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListTeamMembers`: ListTeamMembersResponse
    fmt.Fprintf(os.Stdout, "Response from `TeamApi.ListTeamMembers`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListTeamMembersRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store** | **string** | A store id, or &#39;all&#39; (members holding the all-stores entry). | 
 **role** | **string** | A preset id (viewer…admin), &#39;custom&#39;, the account role &#39;account_admin&#39;, or &#x60;role:&lt;id&gt;&#x60; (a saved team role&#39;s followers). | 
 **permission** | **string** |  | 
 **status** | **string** | active &#x3D; reaches at least one store; no_stores &#x3D; a seat with no store yet. | 
 **lastActive** | **string** |  | 
 **sort** | **string** |  | 
 **q** | **string** |  | 
 **page** | **float32** |  | 
 **pageSize** | **float32** |  | 

### Return type

**ListTeamMembersResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListTeamRoles

> ListTeamRolesResponse ListTeamRoles(ctx).Page(page).PageSize(pageSize).Execute()

List the saved custom team roles, each with how many store grants follow it.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    page := float32(8.14) // float32 |  (optional)
    pageSize := float32(8.14) // float32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TeamApi.ListTeamRoles(context.Background()).Page(page).PageSize(pageSize).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TeamApi.ListTeamRoles``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListTeamRoles`: ListTeamRolesResponse
    fmt.Fprintf(os.Stdout, "Response from `TeamApi.ListTeamRoles`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListTeamRolesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **float32** |  | 
 **pageSize** | **float32** |  | 

### Return type

**ListTeamRolesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListTeamStores

> ListTeamStoresResponse ListTeamStores(ctx).Execute()

The stores whose team you may see, invite to and manage.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TeamApi.ListTeamStores(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TeamApi.ListTeamStores``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListTeamStores`: ListTeamStoresResponse
    fmt.Fprintf(os.Stdout, "Response from `TeamApi.ListTeamStores`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListTeamStoresRequest struct via the builder pattern


### Return type

**ListTeamStoresResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateTeam

> OkResponse UpdateTeam(ctx, memberId).UpdateTeamRequest(updateTeamRequest).Execute()

Update a team member's scopes (owner only).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    memberId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 
    updateTeamRequest := *openapiclient.NewUpdateTeamRequest([]string{"Scopes_example"}) // UpdateTeamRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TeamApi.UpdateTeam(context.Background(), memberId).UpdateTeamRequest(updateTeamRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TeamApi.UpdateTeam``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateTeam`: OkResponse
    fmt.Fprintf(os.Stdout, "Response from `TeamApi.UpdateTeam`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**memberId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateTeamRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateTeamRequest** | **UpdateTeamRequest** |  | 

### Return type

**OkResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateTeamAlertRouting

> UpdateTeamAlertRoutingResponse UpdateTeamAlertRouting(ctx).UpdateTeamAlertRoutingRequest(updateTeamAlertRoutingRequest).Execute()

Set who gets one alert group's alerts in a store (teammates, the owner, channels).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    updateTeamAlertRoutingRequest := *openapiclient.NewUpdateTeamAlertRoutingRequest("Group_example", []string{"MemberUserIds_example"}) // UpdateTeamAlertRoutingRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TeamApi.UpdateTeamAlertRouting(context.Background()).UpdateTeamAlertRoutingRequest(updateTeamAlertRoutingRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TeamApi.UpdateTeamAlertRouting``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateTeamAlertRouting`: UpdateTeamAlertRoutingResponse
    fmt.Fprintf(os.Stdout, "Response from `TeamApi.UpdateTeamAlertRouting`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateTeamAlertRoutingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateTeamAlertRoutingRequest** | **UpdateTeamAlertRoutingRequest** |  | 

### Return type

**UpdateTeamAlertRoutingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateTeamMemberGovernance

> GetTeamMemberGovernanceResponse UpdateTeamMemberGovernance(ctx, id).UpdateTeamMemberGovernanceRequest(updateTeamMemberGovernanceRequest).Execute()

Set or clear a teammate's access window (end date) and working hours.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    id := "id_example" // string | 
    updateTeamMemberGovernanceRequest := *openapiclient.NewUpdateTeamMemberGovernanceRequest() // UpdateTeamMemberGovernanceRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TeamApi.UpdateTeamMemberGovernance(context.Background(), id).UpdateTeamMemberGovernanceRequest(updateTeamMemberGovernanceRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TeamApi.UpdateTeamMemberGovernance``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateTeamMemberGovernance`: GetTeamMemberGovernanceResponse
    fmt.Fprintf(os.Stdout, "Response from `TeamApi.UpdateTeamMemberGovernance`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateTeamMemberGovernanceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateTeamMemberGovernanceRequest** | **UpdateTeamMemberGovernanceRequest** |  | 

### Return type

**GetTeamMemberGovernanceResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateTeamMemberStore

> TeamMemberStoreResponse UpdateTeamMemberStore(ctx, id, store).UpdateTeamMemberStoreRequest(updateTeamMemberStoreRequest).Execute()

Set a member's permissions and limits in one store.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    id := "id_example" // string | 
    store := "store_example" // string | 
    updateTeamMemberStoreRequest := *openapiclient.NewUpdateTeamMemberStoreRequest() // UpdateTeamMemberStoreRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TeamApi.UpdateTeamMemberStore(context.Background(), id, store).UpdateTeamMemberStoreRequest(updateTeamMemberStoreRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TeamApi.UpdateTeamMemberStore``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateTeamMemberStore`: TeamMemberStoreResponse
    fmt.Fprintf(os.Stdout, "Response from `TeamApi.UpdateTeamMemberStore`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 
**store** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateTeamMemberStoreRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **updateTeamMemberStoreRequest** | **UpdateTeamMemberStoreRequest** |  | 

### Return type

**TeamMemberStoreResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateTeamRole

> CreateTeamRoleResponse UpdateTeamRole(ctx, id).UpdateTeamRoleRequest(updateTeamRoleRequest).Execute()

Change a saved team role; a permission change reaches every store grant following it.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    id := "id_example" // string | 
    updateTeamRoleRequest := *openapiclient.NewUpdateTeamRoleRequest() // UpdateTeamRoleRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TeamApi.UpdateTeamRole(context.Background(), id).UpdateTeamRoleRequest(updateTeamRoleRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TeamApi.UpdateTeamRole``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateTeamRole`: CreateTeamRoleResponse
    fmt.Fprintf(os.Stdout, "Response from `TeamApi.UpdateTeamRole`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateTeamRoleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateTeamRoleRequest** | **UpdateTeamRoleRequest** |  | 

### Return type

**CreateTeamRoleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateTeamSecurity

> GetTeamSecurityResponse UpdateTeamSecurity(ctx).UpdateTeamSecurityRequest(updateTeamSecurityRequest).Execute()

Require (or stop requiring) two-step sign-in of every teammate.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    updateTeamSecurityRequest := *openapiclient.NewUpdateTeamSecurityRequest(false) // UpdateTeamSecurityRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TeamApi.UpdateTeamSecurity(context.Background()).UpdateTeamSecurityRequest(updateTeamSecurityRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TeamApi.UpdateTeamSecurity``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateTeamSecurity`: GetTeamSecurityResponse
    fmt.Fprintf(os.Stdout, "Response from `TeamApi.UpdateTeamSecurity`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateTeamSecurityRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateTeamSecurityRequest** | **UpdateTeamSecurityRequest** |  | 

### Return type

**GetTeamSecurityResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

