# Class: Author

Represents an author or artist
https://api.mangadex.org/docs.html#tag/Author

## Table of contents

### Constructors

- [constructor](../wiki/Author#constructor)

### Properties

- [biography](../wiki/Author#biography)
- [createdAt](../wiki/Author#createdat)
- [id](../wiki/Author#id)
- [imageUrl](../wiki/Author#imageurl)
- [manga](../wiki/Author#manga)
- [name](../wiki/Author#name)
- [updatedAt](../wiki/Author#updatedat)

### Methods

- [create](../wiki/Author#create)
- [get](../wiki/Author#get)
- [getByQuery](../wiki/Author#getbyquery)
- [getMultiple](../wiki/Author#getmultiple)
- [search](../wiki/Author#search)

## Constructors

### constructor

• **new Author**(`context`)

There is no reason to directly create an author object. Use static methods, ie 'get()'.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `context` | `any` | Either an API response or Mangadex id |

#### Defined in

[index.d.ts:1688](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1688)

## Properties

### biography

• **biography**: `string`[]

Author/Artist biography

#### Defined in

[index.d.ts:1704](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1704)

___

### createdAt

• **createdAt**: `Date`

The date of this author/artist page creation

#### Defined in

[index.d.ts:1709](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1709)

___

### id

• **id**: `string`

#### Defined in

[index.d.ts:1689](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1689)

___

### imageUrl

• **imageUrl**: `string`

Image URL for this author/artist

#### Defined in

[index.d.ts:1699](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1699)

___

### manga

• **manga**: `Relationship`<[`Manga`](../wiki/Manga)\>[]

Manga this author/artist has been attributed to

#### Defined in

[index.d.ts:1719](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1719)

___

### name

• **name**: `string`

Name of this author/artist

#### Defined in

[index.d.ts:1694](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1694)

___

### updatedAt

• **updatedAt**: `Date`

The date the author/artist was last updated

#### Defined in

[index.d.ts:1714](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1714)

## Methods

### create

▸ `Static` **create**(`name?`, `options?`): `Promise`<[`Author`](../wiki/Author)\>

Create a new Author.

#### Parameters

| Name | Type |
| :------ | :------ |
| `name?` | `string` |
| `options?` | `any` |

#### Returns

`Promise`<[`Author`](../wiki/Author)\>

#### Defined in

[index.d.ts:1650](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1650)

___

### get

▸ `Static` **get**(`id`, `includeSubObjects?`): `Promise`<[`Author`](../wiki/Author)\>

Retrieves and returns a author by its id

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | `string` | Mangadex id |
| `includeSubObjects?` | `boolean` | - |

#### Returns

`Promise`<[`Author`](../wiki/Author)\>

#### Defined in

[index.d.ts:1663](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1663)

___

### getByQuery

▸ `Static` **getByQuery**(`searchParameters?`): `Promise`<[`Author`](../wiki/Author)\>

Performs a search for one author and returns that author

#### Parameters

| Name | Type |
| :------ | :------ |
| `searchParameters?` | `string` \| { `ids?`: `string`[] ; `limit?`: `number` ; `name?`: `string` ; `offset?`: `number` ; `order?`: { `name?`: ``"asc"`` \| ``"desc"``  }  } |

#### Returns

`Promise`<[`Author`](../wiki/Author)\>

#### Defined in

[index.d.ts:1669](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1669)

___

### getMultiple

▸ `Static` **getMultiple**(...`ids`): `Promise`<[`Author`](../wiki/Author)[]\>

Gets multiple authors

#### Parameters

| Name | Type |
| :------ | :------ |
| `...ids` | (`string` \| [`Author`](../wiki/Author) \| `Relationship`<[`Author`](../wiki/Author)\>)[] |

#### Returns

`Promise`<[`Author`](../wiki/Author)[]\>

#### Defined in

[index.d.ts:1656](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1656)

___

### search

▸ `Static` **search**(`searchParameters?`, `includeSubObjects?`): `Promise`<[`Author`](../wiki/Author)[]\>

Peforms a search and returns an array of a authors/artists.
https://api.mangadex.org/docs.html#operation/get-author

#### Parameters

| Name | Type |
| :------ | :------ |
| `searchParameters?` | `string` \| { `ids?`: `string`[] ; `limit?`: `number` ; `name?`: `string` ; `offset?`: `number` ; `order?`: { `name?`: ``"asc"`` \| ``"desc"``  }  } |
| `includeSubObjects?` | `boolean` |

#### Returns

`Promise`<[`Author`](../wiki/Author)[]\>

#### Defined in

[index.d.ts:1629](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1629)
