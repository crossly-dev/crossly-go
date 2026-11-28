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
[**DeleteTeamMemberStore**](TeamApi.md#DeleteTeamMemberStore) | **Delete** /v1/team/members/{id}/stores/{store} | Remove a team member from one store (their other stores stay).
[**GetAssignee**](TeamApi.md#GetAssignee) | **Get** /v1/assignees | The teammates work can be assigned to (active seats; isMe marks yours).
[**GetTeam**](TeamApi.md#GetTeam) | **Get** /v1/team | List pending team invitations + active members.
[**GetTeamMember**](TeamApi.md#GetTeamMember) | **Get** /v1/team/members/{id} | One team member: added, last active and the stores they staff.
[**GetTeamMemberStore**](TeamApi.md#GetTeamMemberStore) | **Get** /v1/team/members/{id}/stores/{store} | A member&#39;s permissions and limits in one store (&#x60;all&#x60; &#x3D; all current and future stores).
[**ListTeamInvites**](TeamApi.md#ListTeamInvites) | **Get** /v1/team/invites | List team invitations with the stores each adds the person to.
[**ListTeamMembers**](TeamApi.md#ListTeamMembers) | **Get** /v1/team/members | List team members with the stores each staffs (search, store, preset, permission, status, last active).
[**ListTeamStores**](TeamApi.md#ListTeamStores) | **Get** /v1/team/stores | The stores whose team you may see, invite to and manage.
[**UpdateTeam**](TeamApi.md#UpdateTeam) | **Patch** /v1/team/{memberId} | Update a team member&#39;s scopes (owner only).
[**UpdateTeamMemberStore**](TeamApi.md#UpdateTeamMemberStore) | **Put** /v1/team/members/{id}/stores/{store} | Set a member&#39;s permissions and limits in one store.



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
    createTeamInviteRequest := *openapiclient.NewCreateTeamInviteRequest("InviteeEmail_example", []openapiclient.CreateTeamMemberStoreRequest{*openapiclient.NewCreateTeamMemberStoreRequest([]string{"Permissions_example"}, "Store_example")}) // CreateTeamInviteRequest | 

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
    createTeamMemberStoreRequest := *openapiclient.NewCreateTeamMemberStoreRequest([]string{"Permissions_example"}, "Store_example") // CreateTeamMemberStoreRequest | 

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


## DeleteTeamMemberStore

> UpdateGroupBuyResponse DeleteTeamMemberStore(ctx, id, store).Execute()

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
    // response from `DeleteTeamMemberStore`: UpdateGroupBuyResponse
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

**UpdateGroupBuyResponse**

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
    role := "role_example" // string | A preset id (viewer…admin), 'custom', or the account role 'account_admin'. (optional)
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
 **role** | **string** | A preset id (viewer…admin), &#39;custom&#39;, or the account role &#39;account_admin&#39;. | 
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
    updateTeamMemberStoreRequest := *openapiclient.NewUpdateTeamMemberStoreRequest([]string{"Permissions_example"}) // UpdateTeamMemberStoreRequest | 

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

