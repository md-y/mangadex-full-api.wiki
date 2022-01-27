# Class: Manga

Represents a manga object
https://api.mangadex.org/docs.html#tag/Manga

## Table of contents

### Constructors

- [constructor](../wiki/Manga#constructor)

### Properties

- [artists](../wiki/Manga#artists)
- [authors](../wiki/Manga#authors)
- [contentRating](../wiki/Manga#contentrating)
- [createdAt](../wiki/Manga#createdat)
- [id](../wiki/Manga#id)
- [isLocked](../wiki/Manga#islocked)
- [lastChapter](../wiki/Manga#lastchapter)
- [lastVolume](../wiki/Manga#lastvolume)
- [links](../wiki/Manga#links)
- [localizedAltTitles](../wiki/Manga#localizedalttitles)
- [localizedDescription](../wiki/Manga#localizeddescription)
- [localizedTitle](../wiki/Manga#localizedtitle)
- [mainCover](../wiki/Manga#maincover)
- [originalLanguage](../wiki/Manga#originallanguage)
- [publicationDemographic](../wiki/Manga#publicationdemographic)
- [relatedManga](../wiki/Manga#relatedmanga)
- [status](../wiki/Manga#status)
- [tags](../wiki/Manga#tags)
- [updatedAt](../wiki/Manga#updatedat)
- [version](../wiki/Manga#version)
- [year](../wiki/Manga#year)

### Accessors

- [altTitles](../wiki/Manga#alttitles)
- [description](../wiki/Manga#description)
- [title](../wiki/Manga#title)

### Methods

- [addToList](../wiki/Manga#addtolist)
- [changeFollowship](../wiki/Manga#changefollowship)
- [createUploadSession](../wiki/Manga#createuploadsession)
- [getAggregate](../wiki/Manga#getaggregate)
- [getCovers](../wiki/Manga#getcovers)
- [getFeed](../wiki/Manga#getfeed)
- [getReadChapters](../wiki/Manga#getreadchapters)
- [getReadingStatus](../wiki/Manga#getreadingstatus)
- [getStatistics](../wiki/Manga#getstatistics)
- [setReadingStatus](../wiki/Manga#setreadingstatus)
- [update](../wiki/Manga#update)
- [changeFollowship](../wiki/Manga#changefollowship)
- [create](../wiki/Manga#create)
- [createUploadSession](../wiki/Manga#createuploadsession)
- [get](../wiki/Manga#get)
- [getAggregate](../wiki/Manga#getaggregate)
- [getAllReadingStatuses](../wiki/Manga#getallreadingstatuses)
- [getAllTags](../wiki/Manga#getalltags)
- [getByQuery](../wiki/Manga#getbyquery)
- [getCovers](../wiki/Manga#getcovers)
- [getCurrentUploadSession](../wiki/Manga#getcurrentuploadsession)
- [getFeed](../wiki/Manga#getfeed)
- [getFollowedFeed](../wiki/Manga#getfollowedfeed)
- [getFollowedManga](../wiki/Manga#getfollowedmanga)
- [getMultiple](../wiki/Manga#getmultiple)
- [getRandom](../wiki/Manga#getrandom)
- [getReadChapters](../wiki/Manga#getreadchapters)
- [getReadingStatus](../wiki/Manga#getreadingstatus)
- [getStatistics](../wiki/Manga#getstatistics)
- [getTag](../wiki/Manga#gettag)
- [search](../wiki/Manga#search)
- [setReadingStatus](../wiki/Manga#setreadingstatus)

## Constructors

### constructor

• **new Manga**(`context`)

There is no reason to directly create a manga object. Use static methods, ie 'get()'.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `context` | `any` | Either an API response or Mangadex id |

#### Defined in

[index.d.ts:1345](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1345)

## Properties

### artists

• **artists**: `Relationship`<[`Author`](../wiki/Author)\>[]

Artists attributed to this manga

#### Defined in

[index.d.ts:1428](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1428)

___

### authors

• **authors**: `Relationship`<[`Author`](../wiki/Author)\>[]

Authors attributed to this manga

#### Defined in

[index.d.ts:1423](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1423)

___

### contentRating

• **contentRating**: ``"safe"`` \| ``"suggestive"`` \| ``"erotica"`` \| ``"pornographic"``

The content rating of this manga

#### Defined in

[index.d.ts:1408](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1408)

___

### createdAt

• **createdAt**: `Date`

The date of this manga's page creation

#### Defined in

[index.d.ts:1413](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1413)

___

### id

• **id**: `string`

#### Defined in

[index.d.ts:1346](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1346)

___

### isLocked

• **isLocked**: `boolean`

Is this Manga locked?

#### Defined in

[index.d.ts:1366](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1366)

___

### lastChapter

• **lastChapter**: `string`

This manga's last chapter based on the default feed order

#### Defined in

[index.d.ts:1387](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1387)

___

### lastVolume

• **lastVolume**: `string`

This manga's last volume based on the default feed order

#### Defined in

[index.d.ts:1382](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1382)

___

### links

• **links**: `Links`

Link object representing links to other websites about this manga
https://api.mangadex.org/docs.html#section/Static-data/Manga-links-data

#### Defined in

[index.d.ts:1372](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1372)

___

### localizedAltTitles

• **localizedAltTitles**: `LocalizedString`[]

Alt titles with different localization options

#### Defined in

[index.d.ts:1356](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1356)

___

### localizedDescription

• **localizedDescription**: `LocalizedString`

Description with different localization options

#### Defined in

[index.d.ts:1361](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1361)

___

### localizedTitle

• **localizedTitle**: `LocalizedString`

Main title with different localization options

#### Defined in

[index.d.ts:1351](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1351)

___

### mainCover

• **mainCover**: `Relationship`<[`Cover`](../wiki/Cover)\>

This manga's main cover. Use 'getCovers' to retrive other covers

#### Defined in

[index.d.ts:1433](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1433)

___

### originalLanguage

• **originalLanguage**: `string`

2-letter code for the original language of this manga

#### Defined in

[index.d.ts:1377](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1377)

___

### publicationDemographic

• **publicationDemographic**: ``"shounen"`` \| ``"shoujo"`` \| ``"josei"`` \| ``"seinen"``

Publication demographic of this manga
https://api.mangadex.org/docs.html#section/Static-data/Manga-publication-demographic

#### Defined in

[index.d.ts:1393](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1393)

___

### relatedManga

• **relatedManga**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `adapted_from` | [`Manga`](../wiki/Manga)[] |
| `alternate_story` | [`Manga`](../wiki/Manga)[] |
| `based_on` | [`Manga`](../wiki/Manga)[] |
| `colored` | [`Manga`](../wiki/Manga)[] |
| `doujinshi` | [`Manga`](../wiki/Manga)[] |
| `main_story` | [`Manga`](../wiki/Manga)[] |
| `monochrome` | [`Manga`](../wiki/Manga)[] |
| `prequel` | [`Manga`](../wiki/Manga)[] |
| `preserialization` | [`Manga`](../wiki/Manga)[] |
| `same_franchise` | [`Manga`](../wiki/Manga)[] |
| `sequel` | [`Manga`](../wiki/Manga)[] |
| `serialization` | [`Manga`](../wiki/Manga)[] |
| `shared_universe` | [`Manga`](../wiki/Manga)[] |
| `side_story` | [`Manga`](../wiki/Manga)[] |
| `spin_off` | [`Manga`](../wiki/Manga)[] |

#### Defined in

[index.d.ts:1461](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1461)

___

### status

• **status**: ``"ongoing"`` \| ``"completed"`` \| ``"hiatus"`` \| ``"cancelled"``

Publication/Scanlation status of this manga

#### Defined in

[index.d.ts:1398](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1398)

___

### tags

• **tags**: `Tag`[]

Array of tags for this manga

#### Defined in

[index.d.ts:1438](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1438)

___

### updatedAt

• **updatedAt**: `Date`

The date the manga was last updated

#### Defined in

[index.d.ts:1418](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1418)

___

### version

• **version**: `number`

The version of this manga (incremented by updating manga data)

#### Defined in

[index.d.ts:1482](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1482)

___

### year

• **year**: `number`

Year of this manga's publication

#### Defined in

[index.d.ts:1403](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1403)

## Accessors

### altTitles

• `get` **altTitles**(): `string`[]

Alt titles array based on global locale

#### Returns

`string`[]

#### Defined in

[index.d.ts:1492](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1492)

___

### description

• `get` **description**(): `string`

Description string based on global locale

#### Returns

`string`

#### Defined in

[index.d.ts:1497](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1497)

___

### title

• `get` **title**(): `string`

Main title string based on global locale

#### Returns

`string`

#### Defined in

[index.d.ts:1487](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1487)

## Methods

### addToList

▸ **addToList**(`list`): `Promise`<`void`\>

Adds this manga to a list

#### Parameters

| Name | Type |
| :------ | :------ |
| `list` | `string` \| [`List`](../wiki/List) |

#### Returns

`Promise`<`void`\>

#### Defined in

[index.d.ts:1556](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1556)

___

### changeFollowship

▸ **changeFollowship**(`follow?`): `Promise`<[`Manga`](../wiki/Manga)\>

Makes the logged in user either follow or unfollow this manga

#### Parameters

| Name | Type |
| :------ | :------ |
| `follow?` | `boolean` |

#### Returns

`Promise`<[`Manga`](../wiki/Manga)\>

#### Defined in

[index.d.ts:1575](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1575)

___

### createUploadSession

▸ **createUploadSession**(...`groups`): `Promise`<`UploadSession`\>

Creates a new upload session with this manga as the target

#### Parameters

| Name | Type |
| :------ | :------ |
| `...groups` | (`string` \| [`Group`](../wiki/Group))[] |

#### Returns

`Promise`<`UploadSession`\>

#### Defined in

[index.d.ts:1512](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1512)

___

### getAggregate

▸ **getAggregate**(...`languages`): `Promise`<{ [x: string]: { `chapters`: { [x: string]: { `chapter`: `string` ; `count`: `number` ; `id`: `string` ; `others`: `string`[]  };  } ; `count`: `number` ; `volume`: `string`  };  }\>

Returns a summary of every chapter for this manga including each of their numbers and volumes they belong to
https://api.mangadex.org/docs.html#operation/post-manga

#### Parameters

| Name | Type |
| :------ | :------ |
| `...languages` | `string`[] |

#### Returns

`Promise`<{ [x: string]: { `chapters`: { [x: string]: { `chapter`: `string` ; `count`: `number` ; `id`: `string` ; `others`: `string`[]  };  } ; `count`: `number` ; `volume`: `string`  };  }\>

#### Defined in

[index.d.ts:1587](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1587)

___

### getCovers

▸ **getCovers**(): `Promise`<[`Cover`](../wiki/Cover)[]\>

Returns all covers for this manga

#### Returns

`Promise`<[`Cover`](../wiki/Cover)[]\>

#### Defined in

[index.d.ts:1517](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1517)

___

### getFeed

▸ **getFeed**(`parameterObject?`, `includeSubObjects?`): `Promise`<[`Chapter`](../wiki/Chapter)[]\>

Returns a feed of this manga's chapters.

#### Parameters

| Name | Type |
| :------ | :------ |
| `parameterObject?` | `number` \| { `createdAtSince?`: `string` ; `limit?`: `number` ; `offset?`: `number` ; `order?`: { `chapter?`: ``"asc"`` \| ``"desc"`` ; `createdAt?`: ``"asc"`` \| ``"desc"`` ; `publishAt?`: ``"asc"`` \| ``"desc"`` ; `updatedAt?`: ``"asc"`` \| ``"desc"`` ; `volume?`: ``"asc"`` \| ``"desc"``  } ; `publishAtSince?`: `string` ; `translatedLanguage?`: `string`[] ; `updatedAtSince?`: `string`  } |
| `includeSubObjects?` | `boolean` |

#### Returns

`Promise`<[`Chapter`](../wiki/Chapter)[]\>

#### Defined in

[index.d.ts:1524](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1524)

___

### getReadChapters

▸ **getReadChapters**(): `Promise`<[`Chapter`](../wiki/Chapter)[]\>

Returns an array of every chapter that has been marked as read for this manga

#### Returns

`Promise`<[`Chapter`](../wiki/Chapter)[]\>

#### Defined in

[index.d.ts:1580](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1580)

___

### getReadingStatus

▸ **getReadingStatus**(): `Promise`<``"completed"`` \| ``"reading"`` \| ``"on_hold"`` \| ``"plan_to_read"`` \| ``"dropped"`` \| ``"re_reading"``\>

Retrieves the logged in user's reading status for this manga.
If there is no status, null is returned

#### Returns

`Promise`<``"completed"`` \| ``"reading"`` \| ``"on_hold"`` \| ``"plan_to_read"`` \| ``"dropped"`` \| ``"re_reading"``\>

#### Defined in

[index.d.ts:1562](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1562)

___

### getStatistics

▸ **getStatistics**(): `Object`

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `follows` | `number` |
| `rating` | `Object` |
| `rating.average` | `number` |
| `rating.distribution` | `Object` |

#### Defined in

[index.d.ts:1498](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1498)

___

### setReadingStatus

▸ **setReadingStatus**(`status?`): `Promise`<[`Manga`](../wiki/Manga)\>

Sets the logged in user's reading status for this manga.
Call without arguments to clear the reading status

#### Parameters

| Name | Type |
| :------ | :------ |
| `status?` | ``"completed"`` \| ``"reading"`` \| ``"on_hold"`` \| ``"plan_to_read"`` \| ``"dropped"`` \| ``"re_reading"`` |

#### Returns

`Promise`<[`Manga`](../wiki/Manga)\>

#### Defined in

[index.d.ts:1569](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1569)

___

### update

▸ **update**(): `Promise`<[`Manga`](../wiki/Manga)\>

Updates a manga's information using the information stored in the model and returns a new Manga.

#### Returns

`Promise`<[`Manga`](../wiki/Manga)\>

#### Defined in

[index.d.ts:1605](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1605)

___

### changeFollowship

▸ `Static` **changeFollowship**(`id`, `follow?`): `Promise`<`void`\>

Makes the logged in user either follow or unfollow a manga

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |
| `follow?` | `boolean` |

#### Returns

`Promise`<`void`\>

#### Defined in

[index.d.ts:1257](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1257)

___

### create

▸ `Static` **create**(`title?`, `originalLanguage?`, `status?`, `contentRating?`, `options?`): `Promise`<[`Manga`](../wiki/Manga)\>

Creates a manga.

#### Parameters

| Name | Type |
| :------ | :------ |
| `title?` | `any` |
| `originalLanguage?` | `string` |
| `status?` | ``"ongoing"`` \| ``"completed"`` \| ``"hiatus"`` \| ``"cancelled"`` |
| `contentRating?` | ``"safe"`` \| ``"suggestive"`` \| ``"erotica"`` \| ``"pornographic"`` |
| `options?` | `any` |

#### Returns

`Promise`<[`Manga`](../wiki/Manga)\>

#### Defined in

[index.d.ts:1045](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1045)

___

### createUploadSession

▸ `Static` **createUploadSession**(`id`, ...`groups`): `Promise`<`UploadSession`\>

Creates a new upload session with a manga as the target

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |
| `...groups` | (`string` \| [`Group`](../wiki/Group))[] |

#### Returns

`Promise`<`UploadSession`\>

#### Defined in

[index.d.ts:1312](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1312)

___

### get

▸ `Static` **get**(`id`, `includeSubObjects?`): `Promise`<[`Manga`](../wiki/Manga)\>

Retrieves and returns a manga by its id

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | `string` | Mangadex id |
| `includeSubObjects?` | `boolean` | - |

#### Returns

`Promise`<[`Manga`](../wiki/Manga)\>

#### Defined in

[index.d.ts:1058](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1058)

___

### getAggregate

▸ `Static` **getAggregate**(`id`, ...`languages`): `Promise`<{ [x: string]: { `chapters`: { [x: string]: { `chapter`: `string` ; `count`: `number` ; `id`: `string` ; `others`: `string`[]  };  } ; `count`: `number` ; `volume`: `string`  };  }\>

Returns a summary of every chapter for a manga including each of their numbers and volumes they belong to
https://api.mangadex.org/docs.html#operation/post-manga

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |
| `...languages` | (`string` \| `string`[])[] |

#### Returns

`Promise`<{ [x: string]: { `chapters`: { [x: string]: { `chapter`: `string` ; `count`: `number` ; `id`: `string` ; `others`: `string`[]  };  } ; `count`: `number` ; `volume`: `string`  };  }\>

#### Defined in

[index.d.ts:1292](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1292)

___

### getAllReadingStatuses

▸ `Static` **getAllReadingStatuses**(): `Object`

Returns the reading status for every manga for this logged in user as an object with Manga ids as keys

#### Returns

`Object`

#### Defined in

[index.d.ts:1215](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1215)

___

### getAllTags

▸ `Static` **getAllTags**(): `Promise`<`Tag`[]\>

Returns an array of every tag available on Mangadex right now.
The result is cached, so subsequent tag requests will have no delay
https://api.mangadex.org/docs.html#operation/get-manga-tag

#### Returns

`Promise`<`Tag`[]\>

#### Defined in

[index.d.ts:1195](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1195)

___

### getByQuery

▸ `Static` **getByQuery**(`searchParameters?`, `includeSubObjects?`): `Promise`<[`Manga`](../wiki/Manga)\>

Performs a search for one manga and returns that manga

#### Parameters

| Name | Type |
| :------ | :------ |
| `searchParameters?` | `string` \| { `artists?`: `string`[] \| [`Author`](../wiki/Author)[] ; `authors?`: `string`[] \| [`Author`](../wiki/Author)[] ; `availableTranslatedLanguage?`: `string`[] ; `contentRating?`: (``"safe"`` \| ``"suggestive"`` \| ``"erotica"`` \| ``"pornographic"``)[] ; `createdAtSince?`: `string` ; `excludedOriginalLanguage?`: `string`[] ; `excludedTags?`: `string`[] \| `Tag`[] ; `excludedTagsMode?`: ``"AND"`` \| ``"OR"`` ; `group?`: `string` ; `hasAvailableChapters?`: `boolean` ; `ids?`: `string`[] ; `includedTags?`: `string`[] \| `Tag`[] ; `includedTagsMode?`: ``"AND"`` \| ``"OR"`` ; `limit?`: `number` ; `offset?`: `number` ; `order?`: { `createdAt?`: ``"asc"`` \| ``"desc"`` ; `followedCount?`: ``"asc"`` \| ``"desc"`` ; `latestUploadedChapter?`: ``"asc"`` \| ``"desc"`` ; `relevance?`: ``"asc"`` \| ``"desc"`` ; `title?`: ``"asc"`` \| ``"desc"`` ; `updatedAt?`: ``"asc"`` \| ``"desc"`` ; `year?`: ``"asc"`` \| ``"desc"``  } ; `originalLanguage?`: `string`[] ; `publicationDemographic?`: (``"shounen"`` \| ``"shoujo"`` \| ``"josei"`` \| ``"seinen"`` \| ``"none"``)[] ; `status?`: (``"ongoing"`` \| ``"completed"`` \| ``"hiatus"`` \| ``"cancelled"``)[] ; `title?`: `string` ; `updatedAtSince?`: `string` ; `year?`: `number`  } |
| `includeSubObjects?` | `boolean` |

#### Returns

`Promise`<[`Manga`](../wiki/Manga)\>

#### Defined in

[index.d.ts:1065](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1065)

___

### getCovers

▸ `Static` **getCovers**(...`id`): `Promise`<[`Cover`](../wiki/Cover)[]\>

Returns all covers for a manga

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...id` | (`string` \| [`Manga`](../wiki/Manga) \| `Relationship`<[`Manga`](../wiki/Manga)\>)[] | Manga id(s) |

#### Returns

`Promise`<[`Cover`](../wiki/Cover)[]\>

#### Defined in

[index.d.ts:1269](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1269)

___

### getCurrentUploadSession

▸ `Static` **getCurrentUploadSession**(): `Promise`<`UploadSession`\>

Returns the currently open upload session for the logged in user.
Returns null if there is no current session

#### Returns

`Promise`<`UploadSession`\>

#### Defined in

[index.d.ts:1318](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1318)

___

### getFeed

▸ `Static` **getFeed**(`id`, `parameterObject?`, `includeSubObjects?`): `Promise`<[`Chapter`](../wiki/Chapter)[]\>

Returns a feed of chapters for a manga

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |
| `parameterObject?` | `number` \| { `createdAtSince?`: `string` ; `limit?`: `number` ; `offset?`: `number` ; `order?`: { `chapter?`: ``"asc"`` \| ``"desc"`` ; `createdAt?`: ``"asc"`` \| ``"desc"`` ; `publishAt?`: ``"asc"`` \| ``"desc"`` ; `updatedAt?`: ``"asc"`` \| ``"desc"`` ; `volume?`: ``"asc"`` \| ``"desc"``  } ; `publishAtSince?`: `string` ; `translatedLanguage?`: `string`[] ; `updatedAtSince?`: `string`  } |
| `includeSubObjects?` | `boolean` |

#### Returns

`Promise`<[`Chapter`](../wiki/Chapter)[]\>

#### Defined in

[index.d.ts:1141](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1141)

___

### getFollowedFeed

▸ `Static` **getFollowedFeed**(`parameterObject?`, `includeSubObjects?`): `Promise`<[`Chapter`](../wiki/Chapter)[]\>

Gets the combined feed of every manga followed by the logged in user

#### Parameters

| Name | Type |
| :------ | :------ |
| `parameterObject?` | `number` \| { `createdAtSince?`: `string` ; `limit?`: `number` ; `offset?`: `number` ; `order?`: { `chapter?`: ``"asc"`` \| ``"desc"`` ; `createdAt?`: ``"asc"`` \| ``"desc"`` ; `publishAt?`: ``"asc"`` \| ``"desc"`` ; `updatedAt?`: ``"asc"`` \| ``"desc"`` ; `volume?`: ``"asc"`` \| ``"desc"``  } ; `publishAtSince?`: `string` ; `translatedLanguage?`: `string`[] ; `updatedAtSince?`: `string`  } |
| `includeSubObjects?` | `boolean` |

#### Returns

`Promise`<[`Chapter`](../wiki/Chapter)[]\>

#### Defined in

[index.d.ts:1224](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1224)

___

### getFollowedManga

▸ `Static` **getFollowedManga**(`limit?`, `offset?`): `Promise`<[`Manga`](../wiki/Manga)[]\>

Returns all manga followed by the logged in user

#### Parameters

| Name | Type |
| :------ | :------ |
| `limit?` | `number` |
| `offset?` | `number` |

#### Returns

`Promise`<[`Manga`](../wiki/Manga)[]\>

#### Defined in

[index.d.ts:1180](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1180)

___

### getMultiple

▸ `Static` **getMultiple**(...`ids`): `Promise`<[`Manga`](../wiki/Manga)[]\>

Gets multiple manga

#### Parameters

| Name | Type |
| :------ | :------ |
| `...ids` | (`string` \| `Relationship`<[`Manga`](../wiki/Manga)\>)[] |

#### Returns

`Promise`<[`Manga`](../wiki/Manga)[]\>

#### Defined in

[index.d.ts:1051](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1051)

___

### getRandom

▸ `Static` **getRandom**(`includeSubObjects?`): `Promise`<[`Manga`](../wiki/Manga)\>

Returns one random manga

#### Parameters

| Name | Type |
| :------ | :------ |
| `includeSubObjects?` | `boolean` |

#### Returns

`Promise`<[`Manga`](../wiki/Manga)\>

#### Defined in

[index.d.ts:1173](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1173)

___

### getReadChapters

▸ `Static` **getReadChapters**(...`ids`): `Promise`<[`Chapter`](../wiki/Chapter)[]\>

Retrieves the read chapters for multiple manga

#### Parameters

| Name | Type |
| :------ | :------ |
| `...ids` | (`string` \| [`Manga`](../wiki/Manga) \| `Relationship`<[`Manga`](../wiki/Manga)\>)[] |

#### Returns

`Promise`<[`Chapter`](../wiki/Chapter)[]\>

#### Defined in

[index.d.ts:1263](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1263)

___

### getReadingStatus

▸ `Static` **getReadingStatus**(`id`): `Promise`<``"completed"`` \| ``"reading"`` \| ``"on_hold"`` \| ``"plan_to_read"`` \| ``"dropped"`` \| ``"re_reading"``\>

Retrieves the logged in user's reading status for a manga.
If there is no status, null is returned

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |

#### Returns

`Promise`<``"completed"`` \| ``"reading"`` \| ``"on_hold"`` \| ``"plan_to_read"`` \| ``"dropped"`` \| ``"re_reading"``\>

#### Defined in

[index.d.ts:1202](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1202)

___

### getStatistics

▸ `Static` **getStatistics**(`id`): `Object`

Returns the rating and follow count of a manga

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `follows` | `number` |
| `rating` | `Object` |
| `rating.average` | `number` |
| `rating.distribution` | `Object` |

#### Defined in

[index.d.ts:1332](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1332)

___

### getTag

▸ `Static` **getTag**(`indentity`): `Promise`<`Tag`\>

Retrieves a tag object based on its id or name ('Oneshot', 'Thriller,' etc).
The result of every available tag is cached, so subsequent tag requests will have no delay
https://api.mangadex.org/docs.html#operation/get-manga-tag

#### Parameters

| Name | Type |
| :------ | :------ |
| `indentity` | `string` |

#### Returns

`Promise`<`Tag`\>

#### Defined in

[index.d.ts:1188](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1188)

___

### search

▸ `Static` **search**(`searchParameters?`, `includeSubObjects?`): `Promise`<[`Manga`](../wiki/Manga)[]\>

Peforms a search and returns an array of manga.
https://api.mangadex.org/docs.html#operation/get-search-manga

#### Parameters

| Name | Type |
| :------ | :------ |
| `searchParameters?` | `string` \| { `artists?`: `string`[] \| [`Author`](../wiki/Author)[] ; `authors?`: `string`[] \| [`Author`](../wiki/Author)[] ; `availableTranslatedLanguage?`: `string`[] ; `contentRating?`: (``"safe"`` \| ``"suggestive"`` \| ``"erotica"`` \| ``"pornographic"``)[] ; `createdAtSince?`: `string` ; `excludedOriginalLanguage?`: `string`[] ; `excludedTags?`: `string`[] \| `Tag`[] ; `excludedTagsMode?`: ``"AND"`` \| ``"OR"`` ; `group?`: `string` ; `hasAvailableChapters?`: `boolean` ; `ids?`: `string`[] ; `includedTags?`: `string`[] \| `Tag`[] ; `includedTagsMode?`: ``"AND"`` \| ``"OR"`` ; `limit?`: `number` ; `offset?`: `number` ; `order?`: { `createdAt?`: ``"asc"`` \| ``"desc"`` ; `followedCount?`: ``"asc"`` \| ``"desc"`` ; `latestUploadedChapter?`: ``"asc"`` \| ``"desc"`` ; `relevance?`: ``"asc"`` \| ``"desc"`` ; `title?`: ``"asc"`` \| ``"desc"`` ; `updatedAt?`: ``"asc"`` \| ``"desc"`` ; `year?`: ``"asc"`` \| ``"desc"``  } ; `originalLanguage?`: `string`[] ; `publicationDemographic?`: (``"shounen"`` \| ``"shoujo"`` \| ``"josei"`` \| ``"seinen"`` \| ``"none"``)[] ; `status?`: (``"ongoing"`` \| ``"completed"`` \| ``"hiatus"`` \| ``"cancelled"``)[] ; `title?`: `string` ; `updatedAtSince?`: `string` ; `year?`: `number`  } |
| `includeSubObjects?` | `boolean` |

#### Returns

`Promise`<[`Manga`](../wiki/Manga)[]\>

#### Defined in

[index.d.ts:983](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L983)

___

### setReadingStatus

▸ `Static` **setReadingStatus**(`id`, `status?`): `Promise`<`void`\>

Sets the logged in user's reading status for this manga.
Call without arguments to clear the reading status

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |
| `status?` | ``"completed"`` \| ``"reading"`` \| ``"on_hold"`` \| ``"plan_to_read"`` \| ``"dropped"`` \| ``"re_reading"`` |

#### Returns

`Promise`<`void`\>

#### Defined in

[index.d.ts:1210](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L1210)
