# Class: Group

Represents a scanlation group
https://api.mangadex.org/docs.html#tag/Group

## Table of contents

### Constructors

- [constructor](../wiki/Group#constructor)

### Properties

- [contactEmail](../wiki/Group#contactemail)
- [createdAt](../wiki/Group#createdat)
- [description](../wiki/Group#description)
- [discord](../wiki/Group#discord)
- [focusedLanguages](../wiki/Group#focusedlanguages)
- [id](../wiki/Group#id)
- [inactive](../wiki/Group#inactive)
- [ircChannel](../wiki/Group#ircchannel)
- [ircServer](../wiki/Group#ircserver)
- [leader](../wiki/Group#leader)
- [locked](../wiki/Group#locked)
- [members](../wiki/Group#members)
- [name](../wiki/Group#name)
- [official](../wiki/Group#official)
- [publishDelay](../wiki/Group#publishdelay)
- [twitter](../wiki/Group#twitter)
- [updatedAt](../wiki/Group#updatedat)
- [verified](../wiki/Group#verified)
- [website](../wiki/Group#website)

### Methods

- [changeFollowship](../wiki/Group#changefollowship)
- [changeFollowship](../wiki/Group#changefollowship)
- [get](../wiki/Group#get)
- [getByQuery](../wiki/Group#getbyquery)
- [getFollowedGroups](../wiki/Group#getfollowedgroups)
- [getMultiple](../wiki/Group#getmultiple)
- [search](../wiki/Group#search)

## Constructors

### constructor

• **new Group**(`context`)

There is no reason to directly create a group object. Use static methods, ie 'get()'.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `context` | `any` | Either an API response or Mangadex id |

#### Defined in

[index.d.ts:1825](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1825)

## Properties

### contactEmail

• **contactEmail**: `string`

Email for this group

#### Defined in

[index.d.ts:1871](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1871)

___

### createdAt

• **createdAt**: `Date`

The date of this group's creation

#### Defined in

[index.d.ts:1836](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1836)

___

### description

• **description**: `string`

The group's custom description

#### Defined in

[index.d.ts:1896](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1896)

___

### discord

• **discord**: `string`

Discord Invite Code for this group

#### Defined in

[index.d.ts:1866](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1866)

___

### focusedLanguages

• **focusedLanguages**: `string`[]

This group's focused languages

#### Defined in

[index.d.ts:1881](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1881)

___

### id

• **id**: `string`

#### Defined in

[index.d.ts:1826](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1826)

___

### inactive

• **inactive**: `boolean`

Is this group inactive?

#### Defined in

[index.d.ts:1891](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1891)

___

### ircChannel

• **ircChannel**: `string`

IRC Channel for this group

#### Defined in

[index.d.ts:1861](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1861)

___

### ircServer

• **ircServer**: `string`

IRC Server for this group

#### Defined in

[index.d.ts:1856](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1856)

___

### leader

• **leader**: `Relationship`<[`User`](../wiki/User)\>

This group's leader

#### Defined in

[index.d.ts:1911](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1911)

___

### locked

• **locked**: `boolean`

Is this group locked?

#### Defined in

[index.d.ts:1846](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1846)

___

### members

• **members**: `Relationship`<[`User`](../wiki/User)\>[]

Array of this group's members

#### Defined in

[index.d.ts:1916](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1916)

___

### name

• **name**: `string`

Name of this group

#### Defined in

[index.d.ts:1831](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1831)

___

### official

• **official**: `boolean`

Is this group an official publisher?

#### Defined in

[index.d.ts:1901](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1901)

___

### publishDelay

• **publishDelay**: `number`

This group's publish delay

#### Defined in

[index.d.ts:1886](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1886)

___

### twitter

• **twitter**: `string`

This group's twitter

#### Defined in

[index.d.ts:1876](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1876)

___

### updatedAt

• **updatedAt**: `Date`

The date the group was last updated

#### Defined in

[index.d.ts:1841](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1841)

___

### verified

• **verified**: `boolean`

Is this group managed by an official publisher?

#### Defined in

[index.d.ts:1906](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1906)

___

### website

• **website**: `string`

Website URL for this group

#### Defined in

[index.d.ts:1851](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1851)

## Methods

### changeFollowship

▸ **changeFollowship**(`follow?`): `Promise`<[`Group`](../wiki/Group)\>

Makes the logged in user either follow or unfollow this group

#### Parameters

| Name | Type |
| :------ | :------ |
| `follow?` | `boolean` |

#### Returns

`Promise`<[`Group`](../wiki/Group)\>

#### Defined in

[index.d.ts:1922](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1922)

___

### changeFollowship

▸ `Static` **changeFollowship**(`id`, `follow?`): `Promise`<`void`\>

Makes the logged in user either follow or unfollow a group

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |
| `follow?` | `boolean` |

#### Returns

`Promise`<`void`\>

#### Defined in

[index.d.ts:1820](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1820)

___

### get

▸ `Static` **get**(`id`, `includeSubObjects?`): `Promise`<[`Group`](../wiki/Group)\>

Retrieves and returns a group by its id

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | `string` | Mangadex id |
| `includeSubObjects?` | `boolean` | - |

#### Returns

`Promise`<[`Group`](../wiki/Group)\>

#### Defined in

[index.d.ts:1781](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1781)

___

### getByQuery

▸ `Static` **getByQuery**(`searchParameters?`): `Promise`<[`Group`](../wiki/Group)\>

Performs a search for one group and returns that group

#### Parameters

| Name | Type |
| :------ | :------ |
| `searchParameters?` | `string` \| { `focusedLanguage?`: `string` ; `ids?`: `string`[] ; `limit?`: `number` ; `name?`: `string` ; `offset?`: `number` ; `order?`: { `createdAt?`: ``"asc"`` \| ``"desc"`` ; `followedCount?`: ``"asc"`` \| ``"desc"`` ; `name?`: ``"asc"`` \| ``"desc"`` ; `relevance?`: ``"asc"`` \| ``"desc"`` ; `updatedAt?`: ``"asc"`` \| ``"desc"``  }  } |

#### Returns

`Promise`<[`Group`](../wiki/Group)\>

#### Defined in

[index.d.ts:1787](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1787)

___

### getFollowedGroups

▸ `Static` **getFollowedGroups**(`limit?`, `offset?`): `Promise`<[`Group`](../wiki/Group)[]\>

Returns all groups followed by the logged in user

#### Parameters

| Name | Type |
| :------ | :------ |
| `limit?` | `number` |
| `offset?` | `number` |

#### Returns

`Promise`<[`Group`](../wiki/Group)[]\>

#### Defined in

[index.d.ts:1813](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1813)

___

### getMultiple

▸ `Static` **getMultiple**(...`ids`): `Promise`<[`Group`](../wiki/Group)[]\>

Gets multiple groups

#### Parameters

| Name | Type |
| :------ | :------ |
| `...ids` | (`string` \| [`Group`](../wiki/Group) \| `Relationship`<[`Group`](../wiki/Group)\>)[] |

#### Returns

`Promise`<[`Group`](../wiki/Group)[]\>

#### Defined in

[index.d.ts:1774](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1774)

___

### search

▸ `Static` **search**(`searchParameters?`, `includeSubObjects?`): `Promise`<[`Group`](../wiki/Group)[]\>

Peforms a search and returns an array of groups.
https://api.mangadex.org/docs.html#operation/get-search-group

#### Parameters

| Name | Type |
| :------ | :------ |
| `searchParameters?` | `string` \| { `focusedLanguage?`: `string` ; `ids?`: `string`[] ; `limit?`: `number` ; `name?`: `string` ; `offset?`: `number` ; `order?`: { `createdAt?`: ``"asc"`` \| ``"desc"`` ; `followedCount?`: ``"asc"`` \| ``"desc"`` ; `name?`: ``"asc"`` \| ``"desc"`` ; `relevance?`: ``"asc"`` \| ``"desc"`` ; `updatedAt?`: ``"asc"`` \| ``"desc"``  }  } |
| `includeSubObjects?` | `boolean` |

#### Returns

`Promise`<[`Group`](../wiki/Group)[]\>

#### Defined in

[index.d.ts:1749](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1749)
