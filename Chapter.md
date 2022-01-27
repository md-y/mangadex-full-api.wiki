# Class: Chapter

Represents a chapter with readable pages
https://api.mangadex.org/docs.html#tag/Chapter

## Table of contents

### Constructors

- [constructor](../wiki/Chapter#constructor)

### Properties

- [chapter](../wiki/Chapter#chapter)
- [createdAt](../wiki/Chapter#createdat)
- [externalUrl](../wiki/Chapter#externalurl)
- [groups](../wiki/Chapter#groups)
- [id](../wiki/Chapter#id)
- [isExternal](../wiki/Chapter#isexternal)
- [manga](../wiki/Chapter#manga)
- [pageNames](../wiki/Chapter#pagenames)
- [pages](../wiki/Chapter#pages)
- [publishAt](../wiki/Chapter#publishat)
- [saverPageNames](../wiki/Chapter#saverpagenames)
- [title](../wiki/Chapter#title)
- [translatedLanguage](../wiki/Chapter#translatedlanguage)
- [updatedAt](../wiki/Chapter#updatedat)
- [uploader](../wiki/Chapter#uploader)
- [volume](../wiki/Chapter#volume)

### Methods

- [changeReadMarker](../wiki/Chapter#changereadmarker)
- [getReadablePages](../wiki/Chapter#getreadablepages)
- [changeReadMarker](../wiki/Chapter#changereadmarker)
- [get](../wiki/Chapter#get)
- [getByQuery](../wiki/Chapter#getbyquery)
- [getMultiple](../wiki/Chapter#getmultiple)
- [search](../wiki/Chapter#search)

## Constructors

### constructor

• **new Chapter**(`context`)

There is no reason to directly create a chapter object. Use static methods, ie 'get()'.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `context` | `any` | Either an API response or Mangadex id |

#### Defined in

[index.d.ts:531](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L531)

## Properties

### chapter

• **chapter**: `string`

This chapter's number/string identifier

#### Defined in

[index.d.ts:542](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L542)

___

### createdAt

• **createdAt**: `Date`

The date of this chapter's creation

#### Defined in

[index.d.ts:557](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L557)

___

### externalUrl

• **externalUrl**: `string`

The external URL to this chapter if it is not hosted on MD. Null if it is hosted on MD

#### Defined in

[index.d.ts:584](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L584)

___

### groups

• **groups**: `Relationship`<[`Group`](../wiki/Group)\>[]

The scanlation groups that are attributed to this chapter

#### Defined in

[index.d.ts:589](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L589)

___

### id

• **id**: `string`

#### Defined in

[index.d.ts:532](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L532)

___

### isExternal

• **isExternal**: `boolean`

Is this chapter only a link to another website (eg Mangaplus) instead of being hosted on MD?

#### Defined in

[index.d.ts:577](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L577)

___

### manga

• **manga**: `Relationship`<[`Manga`](../wiki/Manga)\>

The manga this chapter belongs to

#### Defined in

[index.d.ts:594](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L594)

___

### pageNames

• **pageNames**: `any`[]

#### Defined in

[index.d.ts:578](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L578)

___

### pages

• **pages**: `number`

Page count

#### Defined in

[index.d.ts:572](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L572)

___

### publishAt

• **publishAt**: `Date`

The date this chapter was published

#### Defined in

[index.d.ts:567](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L567)

___

### saverPageNames

• **saverPageNames**: `any`[]

#### Defined in

[index.d.ts:579](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L579)

___

### title

• **title**: `string`

Title of this chapter

#### Defined in

[index.d.ts:547](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L547)

___

### translatedLanguage

• **translatedLanguage**: `string`

Translated language code (2 Letters)

#### Defined in

[index.d.ts:552](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L552)

___

### updatedAt

• **updatedAt**: `Date`

The date this chapter was last updated

#### Defined in

[index.d.ts:562](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L562)

___

### uploader

• **uploader**: `Relationship`<[`User`](../wiki/User)\>

The user who uploaded this chapter

#### Defined in

[index.d.ts:599](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L599)

___

### volume

• **volume**: `string`

This chapter's volume number/string

#### Defined in

[index.d.ts:537](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L537)

## Methods

### changeReadMarker

▸ **changeReadMarker**(`read?`): `Promise`<[`Chapter`](../wiki/Chapter)\>

Marks this chapter as either read or unread

#### Parameters

| Name | Type |
| :------ | :------ |
| `read?` | `boolean` |

#### Returns

`Promise`<[`Chapter`](../wiki/Chapter)\>

#### Defined in

[index.d.ts:615](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L615)

___

### getReadablePages

▸ **getReadablePages**(`saver?`, `forcePort?`): `Promise`<`string`[]\>

Retrieves URLs for actual images from Mangadex @ Home.
This only gives URLs, so it does not report the status of the server to Mangadex @ Home.
Therefore applications that download image data pleaese report failures as stated here:
https://api.mangadex.org/docs.html#section/Reading-a-chapter-using-the-API/Report

#### Parameters

| Name | Type |
| :------ | :------ |
| `saver?` | `boolean` |
| `forcePort?` | `boolean` |

#### Returns

`Promise`<`string`[]\>

#### Defined in

[index.d.ts:609](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L609)

___

### changeReadMarker

▸ `Static` **changeReadMarker**(`id`, `read?`): `Promise`<`void`\>

Marks a chapter as either read or unread

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |
| `read?` | `boolean` |

#### Returns

`Promise`<`void`\>

#### Defined in

[index.d.ts:526](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L526)

___

### get

▸ `Static` **get**(`id`, `includeSubObjects?`): `Promise`<[`Chapter`](../wiki/Chapter)\>

Retrieves and returns a chapter by its id

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | `string` | Mangadex id |
| `includeSubObjects?` | `boolean` | - |

#### Returns

`Promise`<[`Chapter`](../wiki/Chapter)\>

#### Defined in

[index.d.ts:474](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L474)

___

### getByQuery

▸ `Static` **getByQuery**(`searchParameters?`): `Promise`<[`Chapter`](../wiki/Chapter)\>

Performs a search for one chapter and returns that chapter

#### Parameters

| Name | Type |
| :------ | :------ |
| `searchParameters?` | `string` \| { `chapter?`: `string` ; `contentRating?`: (``"safe"`` \| ``"suggestive"`` \| ``"erotica"`` \| ``"pornographic"``)[] ; `createdAtSince?`: `string` ; `excludedOriginalLanguage?`: `string`[] ; `groups?`: `string`[] \| [`Group`](../wiki/Group)[] ; `ids?`: `string`[] ; `limit?`: `number` ; `manga?`: `string` \| [`Manga`](../wiki/Manga) \| `Relationship`<[`Manga`](../wiki/Manga)\> ; `offset?`: `number` ; `order?`: { `chapter?`: ``"asc"`` \| ``"desc"`` ; `createdAt?`: ``"asc"`` \| ``"desc"`` ; `publishAt?`: ``"asc"`` \| ``"desc"`` ; `updatedAt?`: ``"asc"`` \| ``"desc"`` ; `volume?`: ``"asc"`` \| ``"desc"``  } ; `originalLanguage?`: `string`[] ; `publishAtSince?`: `string` ; `title?`: `string` ; `translatedLanguage?`: `string`[] ; `updatedAtSince?`: `string` ; `uploader?`: `string` \| [`User`](../wiki/User) \| `Relationship`<[`User`](../wiki/User)\> ; `volume?`: `string`[]  } |

#### Returns

`Promise`<[`Chapter`](../wiki/Chapter)\>

#### Defined in

[index.d.ts:480](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L480)

___

### getMultiple

▸ `Static` **getMultiple**(...`ids`): `Promise`<[`Chapter`](../wiki/Chapter)[]\>

Gets multiple chapters

#### Parameters

| Name | Type |
| :------ | :------ |
| `...ids` | (`string` \| [`Chapter`](../wiki/Chapter) \| `Relationship`<[`Chapter`](../wiki/Chapter)\>)[] |

#### Returns

`Promise`<[`Chapter`](../wiki/Chapter)[]\>

#### Defined in

[index.d.ts:467](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L467)

___

### search

▸ `Static` **search**(`searchParameters?`, `includeSubObjects?`): `Promise`<[`Chapter`](../wiki/Chapter)[]\>

Peforms a search and returns an array of chapters.
https://api.mangadex.org/docs.html#operation/get-chapter

#### Parameters

| Name | Type |
| :------ | :------ |
| `searchParameters?` | `string` \| { `chapter?`: `string` ; `contentRating?`: (``"safe"`` \| ``"suggestive"`` \| ``"erotica"`` \| ``"pornographic"``)[] ; `createdAtSince?`: `string` ; `excludedOriginalLanguage?`: `string`[] ; `groups?`: `string`[] \| [`Group`](../wiki/Group)[] ; `ids?`: `string`[] ; `limit?`: `number` ; `manga?`: `string` \| [`Manga`](../wiki/Manga) \| `Relationship`<[`Manga`](../wiki/Manga)\> ; `offset?`: `number` ; `order?`: { `chapter?`: ``"asc"`` \| ``"desc"`` ; `createdAt?`: ``"asc"`` \| ``"desc"`` ; `publishAt?`: ``"asc"`` \| ``"desc"`` ; `updatedAt?`: ``"asc"`` \| ``"desc"`` ; `volume?`: ``"asc"`` \| ``"desc"``  } ; `originalLanguage?`: `string`[] ; `publishAtSince?`: `string` ; `title?`: `string` ; `translatedLanguage?`: `string`[] ; `updatedAtSince?`: `string` ; `uploader?`: `string` \| [`User`](../wiki/User) \| `Relationship`<[`User`](../wiki/User)\> ; `volume?`: `string`[]  } |
| `includeSubObjects?` | `boolean` |

#### Returns

`Promise`<[`Chapter`](../wiki/Chapter)[]\>

#### Defined in

[index.d.ts:422](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L422)
