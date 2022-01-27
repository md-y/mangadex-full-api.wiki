# Class: List

Represents a custom, user-created list of manga
https://api.mangadex.org/docs.html#tag/CustomList

## Table of contents

### Constructors

- [constructor](../wiki/List#constructor)

### Properties

- [id](../wiki/List#id)
- [manga](../wiki/List#manga)
- [name](../wiki/List#name)
- [owner](../wiki/List#owner)
- [version](../wiki/List#version)
- [visibility](../wiki/List#visibility)

### Accessors

- [public](../wiki/List#public)

### Methods

- [addManga](../wiki/List#addmanga)
- [changeVisibility](../wiki/List#changevisibility)
- [delete](../wiki/List#delete)
- [getFeed](../wiki/List#getfeed)
- [removeManga](../wiki/List#removemanga)
- [rename](../wiki/List#rename)
- [updateMangaList](../wiki/List#updatemangalist)
- [addManga](../wiki/List#addmanga)
- [create](../wiki/List#create)
- [delete](../wiki/List#delete)
- [get](../wiki/List#get)
- [getFeed](../wiki/List#getfeed)
- [getLoggedInUserLists](../wiki/List#getloggedinuserlists)
- [getUserLists](../wiki/List#getuserlists)
- [removeManga](../wiki/List#removemanga)

## Constructors

### constructor

• **new List**(`context`)

There is no reason to directly create a custom list object. Use static methods, ie 'get()'.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `context` | `any` | Either an API response or Mangadex id |

#### Defined in

[index.d.ts:838](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L838)

## Properties

### id

• **id**: `string`

#### Defined in

[index.d.ts:839](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L839)

___

### manga

• **manga**: `Relationship`<[`Manga`](../wiki/Manga)\>[]

Relationships to all of the manga in this custom list

#### Defined in

[index.d.ts:859](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L859)

___

### name

• **name**: `string`

Name of this custom list

#### Defined in

[index.d.ts:844](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L844)

___

### owner

• **owner**: `Relationship`<[`User`](../wiki/User)\>

This list's owner

#### Defined in

[index.d.ts:864](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L864)

___

### version

• **version**: `string`

Version of this custom list

#### Defined in

[index.d.ts:849](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L849)

___

### visibility

• **visibility**: ``"public"`` \| ``"private"``

String form of this list's visibility

#### Defined in

[index.d.ts:854](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L854)

## Accessors

### public

• `get` **public**(): `boolean`

Is this list public?

#### Returns

`boolean`

#### Defined in

[index.d.ts:869](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L869)

## Methods

### addManga

▸ **addManga**(`manga`): `Promise`<[`List`](../wiki/List)\>

Adds a manga to this list

#### Parameters

| Name | Type |
| :------ | :------ |
| `manga` | `string` \| [`Manga`](../wiki/Manga) |

#### Returns

`Promise`<[`List`](../wiki/List)\>

#### Defined in

[index.d.ts:930](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L930)

___

### changeVisibility

▸ **changeVisibility**(`newVis?`): `Promise`<[`List`](../wiki/List)\>

Changes the visibility a custom list. Must be logged in

#### Parameters

| Name | Type |
| :------ | :------ |
| `newVis?` | ``"public"`` \| ``"private"`` |

#### Returns

`Promise`<[`List`](../wiki/List)\>

#### Defined in

[index.d.ts:918](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L918)

___

### delete

▸ **delete**(): `Promise`<`void`\>

Delete a custom list. Must be logged in

#### Returns

`Promise`<`void`\>

#### Defined in

[index.d.ts:906](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L906)

___

### getFeed

▸ **getFeed**(`parameterObject?`): `Promise`<[`Chapter`](../wiki/Chapter)[]\>

Returns a list of the most recent chapters from the manga in a list
https://api.mangadex.org/docs.html#operation/get-list-id-feed

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `parameterObject?` | `Object` | - |
| `parameterObject.createdAtSince?` | `string` | DateTime string with following format: YYYY-MM-DDTHH:MM:SS |
| `parameterObject.limit?` | `number` | Not limited by API limits (more than 500). Use Infinity for maximum results (use at your own risk) |
| `parameterObject.offset?` | `number` | - |
| `parameterObject.order?` | `Object` | - |
| `parameterObject.order.chapter?` | ``"asc"`` \| ``"desc"`` | - |
| `parameterObject.order.createdAt?` | ``"asc"`` \| ``"desc"`` | - |
| `parameterObject.order.updatedAt?` | ``"asc"`` \| ``"desc"`` | - |
| `parameterObject.order.volume?` | ``"asc"`` \| ``"desc"`` | - |
| `parameterObject.publishAtSince?` | `string` | DateTime string with following format: YYYY-MM-DDTHH:MM:SS |
| `parameterObject.translatedLanguage?` | `string`[] | - |
| `parameterObject.updatedAtSince?` | `string` | DateTime string with following format: YYYY-MM-DDTHH:MM:SS |

#### Returns

`Promise`<[`Chapter`](../wiki/Chapter)[]\>

#### Defined in

[index.d.ts:876](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L876)

___

### removeManga

▸ **removeManga**(`manga`): `Promise`<[`List`](../wiki/List)\>

Removes a manga from this list

#### Parameters

| Name | Type |
| :------ | :------ |
| `manga` | `string` \| [`Manga`](../wiki/Manga) |

#### Returns

`Promise`<[`List`](../wiki/List)\>

#### Defined in

[index.d.ts:936](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L936)

___

### rename

▸ **rename**(`newName`): `Promise`<[`List`](../wiki/List)\>

Renames a custom list. Must be logged in

#### Parameters

| Name | Type |
| :------ | :------ |
| `newName` | `string` |

#### Returns

`Promise`<[`List`](../wiki/List)\>

#### Defined in

[index.d.ts:912](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L912)

___

### updateMangaList

▸ **updateMangaList**(`newList`): `Promise`<[`List`](../wiki/List)\>

Changes the manga in a custom list. Must be logged in

#### Parameters

| Name | Type |
| :------ | :------ |
| `newList` | `string`[] \| [`Manga`](../wiki/Manga)[] |

#### Returns

`Promise`<[`List`](../wiki/List)\>

#### Defined in

[index.d.ts:924](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L924)

___

### addManga

▸ `Static` **addManga**(`listId`, `manga`): `Promise`<`void`\>

Adds a manga to a custom list. Must be logged in

#### Parameters

| Name | Type |
| :------ | :------ |
| `listId` | `string` |
| `manga` | `string` \| [`Manga`](../wiki/Manga) |

#### Returns

`Promise`<`void`\>

#### Defined in

[index.d.ts:761](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L761)

___

### create

▸ `Static` **create**(`name`, `manga`, `visibility?`): `Promise`<[`List`](../wiki/List)\>

Create a new custom list. Must be logged in

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `manga` | `string`[] \| [`Manga`](../wiki/Manga)[] |
| `visibility?` | ``"public"`` \| ``"private"`` |

#### Returns

`Promise`<[`List`](../wiki/List)\>

#### Defined in

[index.d.ts:748](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L748)

___

### delete

▸ `Static` **delete**(`id`): `Promise`<`void`\>

Deletes a custom list. Must be logged in

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |

#### Returns

`Promise`<`void`\>

#### Defined in

[index.d.ts:754](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L754)

___

### get

▸ `Static` **get**(`id`, `includeSubObjects?`): `Promise`<[`List`](../wiki/List)\>

Retrieves and returns a list by its id

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | `string` | Mangadex id |
| `includeSubObjects?` | `boolean` | - |

#### Returns

`Promise`<[`List`](../wiki/List)\>

#### Defined in

[index.d.ts:740](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L740)

___

### getFeed

▸ `Static` **getFeed**(`id`, `parameterObject?`, `includeSubObjects?`): `Promise`<[`Chapter`](../wiki/Chapter)[]\>

Returns a list of the most recent chapters from the manga in a list

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | `string` | Mangadex id of the list |
| `parameterObject?` | `Object` | Information on which chapters to be returned |
| `parameterObject.createdAtSince?` | `string` | DateTime string with following format: YYYY-MM-DDTHH:MM:SS |
| `parameterObject.limit?` | `number` | Not limited by API limits (more than 500). Use Infinity for maximum results (use at your own risk) |
| `parameterObject.offset?` | `number` | - |
| `parameterObject.order?` | `Object` | - |
| `parameterObject.order.chapter?` | ``"asc"`` \| ``"desc"`` | - |
| `parameterObject.order.createdAt?` | ``"asc"`` \| ``"desc"`` | - |
| `parameterObject.order.updatedAt?` | ``"asc"`` \| ``"desc"`` | - |
| `parameterObject.order.volume?` | ``"asc"`` \| ``"desc"`` | - |
| `parameterObject.publishAtSince?` | `string` | DateTime string with following format: YYYY-MM-DDTHH:MM:SS |
| `parameterObject.translatedLanguage?` | `string`[] | - |
| `parameterObject.updatedAtSince?` | `string` | DateTime string with following format: YYYY-MM-DDTHH:MM:SS |
| `includeSubObjects?` | `boolean` | - |

#### Returns

`Promise`<[`Chapter`](../wiki/Chapter)[]\>

#### Defined in

[index.d.ts:808](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L808)

___

### getLoggedInUserLists

▸ `Static` **getLoggedInUserLists**(`limit?`, `offset?`, `includeSubObjects?`): `Promise`<[`List`](../wiki/List)[]\>

Returns all lists created by the logged in user.

#### Parameters

| Name | Type |
| :------ | :------ |
| `limit?` | `number` |
| `offset?` | `number` |
| `includeSubObjects?` | `boolean` |

#### Returns

`Promise`<[`List`](../wiki/List)[]\>

#### Defined in

[index.d.ts:776](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L776)

___

### getUserLists

▸ `Static` **getUserLists**(`user`, `limit?`, `offset?`, `includeSubObjects?`): `Promise`<[`List`](../wiki/List)[]\>

Returns all public lists created by a user.

#### Parameters

| Name | Type |
| :------ | :------ |
| `user` | `string` \| [`User`](../wiki/User) \| `Relationship`<[`User`](../wiki/User)\> |
| `limit?` | `number` |
| `offset?` | `number` |
| `includeSubObjects?` | `boolean` |

#### Returns

`Promise`<[`List`](../wiki/List)[]\>

#### Defined in

[index.d.ts:785](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L785)

___

### removeManga

▸ `Static` **removeManga**(`listId`, `manga`): `Promise`<`void`\>

Removes a manga from a custom list. Must be logged in

#### Parameters

| Name | Type |
| :------ | :------ |
| `listId` | `string` |
| `manga` | `string` \| [`Manga`](../wiki/Manga) |

#### Returns

`Promise`<`void`\>

#### Defined in

[index.d.ts:768](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L768)
