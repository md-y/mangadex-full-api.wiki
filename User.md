# Class: User

Represents an user
https://api.mangadex.org/docs.html#tag/User

## Table of contents

### Constructors

- [constructor](../wiki/User#constructor)

### Properties

- [groups](../wiki/User#groups)
- [id](../wiki/User#id)
- [roles](../wiki/User#roles)
- [username](../wiki/User#username)

### Methods

- [changeFollowship](../wiki/User#changefollowship)
- [changeFollowship](../wiki/User#changefollowship)
- [get](../wiki/User#get)
- [getFollowedUsers](../wiki/User#getfollowedusers)
- [getLoggedInUser](../wiki/User#getloggedinuser)
- [getMultiple](../wiki/User#getmultiple)
- [search](../wiki/User#search)

## Constructors

### constructor

• **new User**(`context`)

There is no reason to directly create a user object. Use static methods, ie 'get()'.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `context` | `any` | Either an API response or Mangadex id |

#### Defined in

[index.d.ts:1995](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1995)

## Properties

### groups

• **groups**: `Relationship`<[`Group`](../wiki/Group)\>[]

Groups this user is a part of

#### Defined in

[index.d.ts:2011](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L2011)

___

### id

• **id**: `string`

#### Defined in

[index.d.ts:1996](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1996)

___

### roles

• **roles**: `string`[]

The roles of this user such as "ROLE_MD_AT_HOME" and "ROLE_ADMIN"

#### Defined in

[index.d.ts:2006](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L2006)

___

### username

• **username**: `string`

Username of this user

#### Defined in

[index.d.ts:2001](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L2001)

## Methods

### changeFollowship

▸ **changeFollowship**(`follow?`): `Promise`<[`User`](../wiki/User)\>

Makes the logged in user either follow or unfollow this user

#### Parameters

| Name | Type |
| :------ | :------ |
| `follow?` | `boolean` |

#### Returns

`Promise`<[`User`](../wiki/User)\>

#### Defined in

[index.d.ts:2017](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L2017)

___

### changeFollowship

▸ `Static` **changeFollowship**(`id`, `follow?`): `Promise`<`void`\>

Makes the logged in user either follow or unfollow a user

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |
| `follow?` | `boolean` |

#### Returns

`Promise`<`void`\>

#### Defined in

[index.d.ts:1990](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1990)

___

### get

▸ `Static` **get**(`id`): `Promise`<[`User`](../wiki/User)\>

Retrieves and returns a user by its id

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | `string` | Mangadex id |

#### Returns

`Promise`<[`User`](../wiki/User)\>

#### Defined in

[index.d.ts:1971](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1971)

___

### getFollowedUsers

▸ `Static` **getFollowedUsers**(`limit?`, `offset?`): `Promise`<[`User`](../wiki/User)[]\>

Returns all users followed by the logged in user

#### Parameters

| Name | Type |
| :------ | :------ |
| `limit?` | `number` |
| `offset?` | `number` |

#### Returns

`Promise`<[`User`](../wiki/User)[]\>

#### Defined in

[index.d.ts:1978](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1978)

___

### getLoggedInUser

▸ `Static` **getLoggedInUser**(): `Promise`<[`User`](../wiki/User)\>

Returns the logged in user as a user object

#### Returns

`Promise`<[`User`](../wiki/User)\>

#### Defined in

[index.d.ts:1983](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1983)

___

### getMultiple

▸ `Static` **getMultiple**(...`ids`): `Promise`<[`User`](../wiki/User)[]\>

Gets multiple users

#### Parameters

| Name | Type |
| :------ | :------ |
| `...ids` | (`string` \| `Relationship`<[`User`](../wiki/User)\>)[] |

#### Returns

`Promise`<[`User`](../wiki/User)[]\>

#### Defined in

[index.d.ts:1965](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1965)

___

### search

▸ `Static` **search**(`searchParameters?`): `Promise`<[`User`](../wiki/User)[]\>

Peforms a search and returns an array of users. Requires authorization
https://api.mangadex.org/docs.html#operation/get-user

#### Parameters

| Name | Type |
| :------ | :------ |
| `searchParameters?` | `string` \| { `ids?`: `string`[] ; `limit?`: `number` ; `offset?`: `number` ; `order?`: { `username?`: ``"asc"`` \| ``"desc"``  } ; `username?`: `string`  } |

#### Returns

`Promise`<[`User`](../wiki/User)[]\>

#### Defined in

[index.d.ts:1945](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1945)
