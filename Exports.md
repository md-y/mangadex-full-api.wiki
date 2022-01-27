# mangadex-full-api

## Table of contents

### Classes

- [Author](../wiki/Author)
- [Chapter](../wiki/Chapter)
- [Cover](../wiki/Cover)
- [Group](../wiki/Group)
- [List](../wiki/List)
- [Manga](../wiki/Manga)
- [User](../wiki/User)

### Functions

- [convertLegacyId](../wiki/Exports#convertlegacyid)
- [login](../wiki/Exports#login)
- [resolveArray](../wiki/Exports#resolvearray)
- [setGlobalLocale](../wiki/Exports#setgloballocale)

## Functions

### convertLegacyId

▸ **convertLegacyId**(`type`, ...`ids`): `Promise`<`string`[]\>

Converts old (pre v5, numeric ids) Mangadex ids to v5 ids.
Any invalid legacy ids will be skipped by Mangadex when remapping, so
call this function for each individual id if this is an issue.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `type` | ``"group"`` \| ``"manga"`` \| ``"chapter"`` \| ``"tag"`` | Type of id |
| `...ids` | (`number` \| `number`[])[] | Array of ids to convert |

#### Returns

`Promise`<`string`[]\>

#### Defined in

[index.d.ts:2027](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L2027)

___

### login

▸ **login**(`username`, `password`, `cacheLocation?`): `Promise`<`void`\>

Required for authorization
https://api.mangadex.org/docs.html#operation/post-auth-login

#### Parameters

| Name | Type |
| :------ | :------ |
| `username` | `string` |
| `password` | `string` |
| `cacheLocation?` | `string` |

#### Returns

`Promise`<`void`\>

#### Defined in

[index.d.ts:2042](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L2042)

___

### resolveArray

▸ **resolveArray**<`T`\>(`relationshipArray`): `Promise`<`T`[]\>

A shortcut for resolving all relationships in an array

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `relationshipArray` | `Relationship`<`T`\>[] |

#### Returns

`Promise`<`T`[]\>

#### Defined in

[index.d.ts:2049](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L2049)

___

### setGlobalLocale

▸ **setGlobalLocale**(`newLocale`): `void`

Sets the global locaization for LocalizedStrings.
Uses 2-letter Mangadex region codes.

#### Parameters

| Name | Type |
| :------ | :------ |
| `newLocale` | `string` |

#### Returns

`void`

#### Defined in

[index.d.ts:2033](https://github.com/md-y/mangadex-full-api/blob/a6df1ef/types/index.d.ts#L2033)
