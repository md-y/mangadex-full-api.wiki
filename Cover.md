# Class: Cover

Represents the cover art of a manga volume
https://api.mangadex.org/docs.html#tag/Cover

## Table of contents

### Constructors

- [constructor](../wiki/Cover#constructor)

### Properties

- [createdAt](../wiki/Cover#createdat)
- [description](../wiki/Cover#description)
- [id](../wiki/Cover#id)
- [image256](../wiki/Cover#image256)
- [image512](../wiki/Cover#image512)
- [imageSource](../wiki/Cover#imagesource)
- [manga](../wiki/Cover#manga)
- [updatedAt](../wiki/Cover#updatedat)
- [uploader](../wiki/Cover#uploader)
- [volume](../wiki/Cover#volume)

### Methods

- [create](../wiki/Cover#create)
- [get](../wiki/Cover#get)
- [getByQuery](../wiki/Cover#getbyquery)
- [getMangaCovers](../wiki/Cover#getmangacovers)
- [getMultiple](../wiki/Cover#getmultiple)
- [search](../wiki/Cover#search)

## Constructors

### constructor

• **new Cover**(`context`)

There is no reason to directly create a cover art object. Use static methods, ie 'get()'.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `context` | `any` | Either an API response or Mangadex id |

#### Defined in

[index.d.ts:287](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L287)

## Properties

### createdAt

• **createdAt**: `Date`

The date of the cover's creation

#### Defined in

[index.d.ts:303](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L303)

___

### description

• **description**: `string`

Description of this cover

#### Defined in

[index.d.ts:298](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L298)

___

### id

• **id**: `string`

#### Defined in

[index.d.ts:288](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L288)

___

### image256

• **image256**: `string`

URL to the 256px image of the cover

#### Defined in

[index.d.ts:333](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L333)

___

### image512

• **image512**: `string`

URL to the 512px image of the cover

#### Defined in

[index.d.ts:328](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L328)

___

### imageSource

• **imageSource**: `string`

URL to the source image of the cover

#### Defined in

[index.d.ts:323](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L323)

___

### manga

• **manga**: `Relationship`<[`Manga`](../wiki/Manga)\>

Manga this is a cover for

#### Defined in

[index.d.ts:313](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L313)

___

### updatedAt

• **updatedAt**: `Date`

The date the cover was last updated

#### Defined in

[index.d.ts:308](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L308)

___

### uploader

• **uploader**: `Relationship`<[`User`](../wiki/User)\>

The user who uploaded this cover

#### Defined in

[index.d.ts:318](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L318)

___

### volume

• **volume**: `string`

Manga volume this is a cover for

#### Defined in

[index.d.ts:293](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L293)

## Methods

### create

▸ `Static` **create**(`mangaId?`, `file?`, `options?`): `Promise`<[`Cover`](../wiki/Cover)\>

Creates a new cover.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `mangaId?` | `string` | - |
| `file?` | `Object` | - |
| `file.data` | `Buffer` | - |
| `file.name` | `string` | - |
| `file.type?` | ``"jpeg"`` \| ``"png"`` \| ``"gif"`` | - |
| `options?` | `Object` | - |
| `options.description?` | `string` | Description of the cover |
| `options.volume?` | ``null`` \| `string` | Volume of the cover |

#### Returns

`Promise`<[`Cover`](../wiki/Cover)\>

#### Defined in

[index.d.ts:228](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L228)

___

### get

▸ `Static` **get**(`id`, `includeSubObjects?`): `Promise`<[`Cover`](../wiki/Cover)\>

Retrieves and returns a cover by its id

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | `string` | Mangadex id |
| `includeSubObjects?` | `boolean` | - |

#### Returns

`Promise`<[`Cover`](../wiki/Cover)\>

#### Defined in

[index.d.ts:163](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L163)

___

### getByQuery

▸ `Static` **getByQuery**(`searchParameters?`): `Promise`<[`Cover`](../wiki/Cover)\>

Performs a search for one manga and returns that manga

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `searchParameters?` | `Object` | - |
| `searchParameters.ids?` | `string`[] \| [`Cover`](../wiki/Cover)[] | Covers ids (limited to 100 per request) |
| `searchParameters.limit?` | `number` | Not limited by API limits (more than 100). Use Infinity for maximum results (use at your own risk) |
| `searchParameters.manga?` | `string`[] \| [`Manga`](../wiki/Manga)[] | Manga ids (limited to 100 per request) |
| `searchParameters.offset?` | `number` | - |
| `searchParameters.order?` | `Object` | - |
| `searchParameters.order.createdAt?` | ``"asc"`` \| ``"desc"`` | - |
| `searchParameters.order.updatedAt?` | ``"asc"`` \| ``"desc"`` | - |
| `searchParameters.order.volume?` | ``"asc"`` \| ``"desc"`` | - |
| `searchParameters.uploaders?` | `string`[] \| [`User`](../wiki/User)[] | User ids (limited to 100 per request) |

#### Returns

`Promise`<[`Cover`](../wiki/Cover)\>

#### Defined in

[index.d.ts:253](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L253)

___

### getMangaCovers

▸ `Static` **getMangaCovers**(...`manga`): `Promise`<[`Cover`](../wiki/Cover)[]\>

Get an array of manga's covers

#### Parameters

| Name | Type |
| :------ | :------ |
| `...manga` | (`string` \| [`Manga`](../wiki/Manga) \| `Relationship`<[`Manga`](../wiki/Manga)\>)[] |

#### Returns

`Promise`<[`Cover`](../wiki/Cover)[]\>

#### Defined in

[index.d.ts:282](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L282)

___

### getMultiple

▸ `Static` **getMultiple**(...`ids`): `Promise`<[`Cover`](../wiki/Cover)[]\>

Gets multiple covers

#### Parameters

| Name | Type |
| :------ | :------ |
| `...ids` | (`string` \| [`Cover`](../wiki/Cover) \| `Relationship`<[`Cover`](../wiki/Cover)\>)[] |

#### Returns

`Promise`<[`Cover`](../wiki/Cover)[]\>

#### Defined in

[index.d.ts:247](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L247)

___

### search

▸ `Static` **search**(`searchParameters?`, `includeSubObjects?`): `Promise`<[`Cover`](../wiki/Cover)[]\>

Peforms a search and returns an array of covers.
https://api.mangadex.org/docs.html#operation/get-cover

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `searchParameters?` | `Object` | - |
| `searchParameters.ids?` | `string`[] \| [`Cover`](../wiki/Cover)[] | Covers ids (limited to 100 per request) |
| `searchParameters.limit?` | `number` | Not limited by API limits (more than 100). Use Infinity for maximum results (use at your own risk) |
| `searchParameters.manga?` | `string`[] \| [`Manga`](../wiki/Manga)[] | Manga ids (limited to 100 per request) |
| `searchParameters.offset?` | `number` | - |
| `searchParameters.order?` | `Object` | - |
| `searchParameters.order.createdAt?` | ``"asc"`` \| ``"desc"`` | - |
| `searchParameters.order.updatedAt?` | ``"asc"`` \| ``"desc"`` | - |
| `searchParameters.order.volume?` | ``"asc"`` \| ``"desc"`` | - |
| `searchParameters.uploaders?` | `string`[] \| [`User`](../wiki/User)[] | User ids (limited to 100 per request) |
| `includeSubObjects?` | `boolean` | - |

#### Returns

`Promise`<[`Cover`](../wiki/Cover)[]\>

#### Defined in

[index.d.ts:184](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L184)
