Everything you type in Diffractor's address bar is a search. This page lists every word it understands; the website's [searching](https://diffractor.com/docs#search) section shows them in use, and the address bar offers completions as you type, each with how many items it would find.

By default a search covers your collection folders. Name a folder to search somewhere else.

## Words and phrases

| You type | Finds |
| --- | --- |
| `london` | Items whose name, tags, description, place or other text match, and photos of anyone whose name starts so |
| `london zac` | Items matching both words, each in any field: a London place and a face named Zac qualify |
| `"new york"` or `'new york'` | The phrase as written. Double a quote to put one inside: `"the ""best"" day"` |

## Combining terms

| Syntax | Means |
| --- | --- |
| `a b`, `a and b`, `a & b` | Both |
| `a or b`, `a \| b` | Either |
| `-a`, `!a` | Not: leaves out what `a` matches |
| `( ... )` | Groups terms: `(#paris or #rome) 2019` |
| `scope:value` | Narrows a word to one property: `tag:holiday`, `camera:canon` |
| `scope:>value`, `scope:<value` | Compares a number or a date: `rating:>3`, `created:<2010` |

## Folders and files

| You type | Finds |
| --- | --- |
| `C:\Photos` | That folder |
| `C:\Photos\**` | That folder and all its subfolders |
| `C:\Photos\*.jpg` | Files matching the wildcard |
| `C:\Photos C:\Videos sunset` | Items in either folder matching the word |
| `-private` | Leaves out every item in a folder whose path holds the word, as well as items the word matches. A minus before a full path does not exclude it |
| `D:`, `MY-SD-CARD` | A drive by its letter, or a removable drive by its volume label |
| `\\server` | The shares a server offers |
| `ext:jpg`, `type:cr3` | Files with that extension |

## Kinds of item

| You type | Finds |
| --- | --- |
| `@photo`, `@video`, `@audio` | Photos, videos, audio |
| `@archive` | ZIP, RAR, 7z and other archives |
| `@c64`, `@commodore` | Commodore 64 disks, tapes, cartridges and programs |
| `@movie`, `@film` | Films |
| `@episode`, `@tv` | TV episodes |
| `@inprogress`, `@watching` | Films and episodes started and not finished |
| `@duplicates`, `@dups` | Items the collection holds more than one copy of |
| `@face`, `@faces` | Photos and videos with at least one face found |
| `@remote` | Items taken in a remote area, far from any named place |

## How it was made

| You type | Finds |
| --- | --- |
| `@raw` | Camera raw photos |
| `@hdr` | HDR: coded with PQ or HLG, or a photo carrying a gain map |
| `@animated` (`@animation`) | Animated pictures |
| `@transparent` (`@alpha`) | Pictures with transparency |
| `@portrait` (`@vertical`), `@landscape` (`@horizontal`), `@square` | The shape as shown, after rotation |
| `@wide` (`@panoramic`) | Shown at least twice as wide as tall |
| `@panorama`, `@pano` | Panoramas the file declares |
| `@slowmo` | Video at 100 frames a second or more |
| `hdr:pq`, `hdr:hlg`, `hdr:"gain map"` | One kind of HDR |
| `bits:10` | Bit depth |
| `fps:30` | Frame rate, as rounded: finds 29.97 too |
| `color:"Display P3"` | Colour profile: `sRGB`, `Display P3`, `BT.2020` and others |

## Dates

Every item has three dates - Original, Created and Modified - described on the [Metadata](Metadata#dates) page.

| You type | Finds |
| --- | --- |
| `2022` | Anything dated in 2022 |
| `may`, `may 2022`, `2022-may` | Any May, or May 2022 |
| `2019-07-13` | That day |
| `original:2022` | Taken in 2022. Also `taken:`, `when:` and `timeline:` |
| `created:"may 2022"` | The file was made then. Also `digitized:` |
| `modified:2022` | Last changed then. Also `updated:` and `changed:` |
| `original:>2019`, `created:<2010-06-01` | Before or after a date |
| `original:30` | Taken in the last 30 days: a date scope with a small number counts days |
| `age:7` | Anything from the last seven days |
| `year:1998` | The year a file states, such as an album's or a film's |

## Tags, ratings and labels

| You type | Finds |
| --- | --- |
| `#london`, `tag:london` | Tagged London |
| `#london #fireworks` | Both tags |
| `#london -#fireworks` | One tag but not the other |
| `#london or #paris` | Either tag |
| `rating:4`, `rating:>3` | Stars. A number from 1 to 5 alone is a rating: `4` |
| `label:red` | The label given |

## Places

| You type | Finds |
| --- | --- |
| `city:"new york"`, `place:"new york"` | Items whose place is New York, including photos located only by GPS |
| `state:california`, `country:italy` | A state or country |
| `near:london` | Items near London |
| `loc:london,10km` | Within a radius: `km`, `m`, `mi` or `miles`, after a comma or a space |
| `loc:51.5074,-0.1278,2km` | Within a radius of a coordinate |
| `latitude:>60`, `longitude:<0` | Compares stored coordinates |
| `with:location`, `without:location` | Items with or without a location, as text or coordinates |
| `with:place` | Items with place text stored in the file |

A place without a radius takes in its suburbs: a city search includes the districts GeoNames lists as part of it.

## People

| You type | Finds |
| --- | --- |
| `person:"jane doe"`, `people:"jane doe"` | Photos and videos naming Jane Doe, or with a face confirmed or suggested as her |
| `person:jane` | Anyone with a word of their name starting so: Jane, Janet, Mary-Jane |
| `person:jane!`, `jane!` | Confirmed faces and names only, no suggestions |
| `with:person`, `without:person` | Photos that name someone, or nobody |
| `face:IMG_1234.jpg:2` | Photos and videos with a face like the second face found in `IMG_1234.jpg` |

See [Faces](Faces#searching) for how these use face scanning.

## Missing metadata

`with:<property>` and `without:<property>` ask whether an item has a property at all: `without:tag`, `without:rating`, `without:title`, `with:lens`, `without:location`, `without:person`.

## Property scopes

Any of these narrows a word to one property. Several have shorter or alternative spellings, shown in brackets.

| Scope | Example |
| --- | --- |
| `album`, `album.artist`, `artist`, `composer`, `performer`, `publisher`, `genre` | `artist:"miles davis"` |
| `title`, `synopsis`, `label` | `title:wedding` |
| `show` (`programme`), `season` | `show:"the office" season:2` |
| `camera` (`model`), `camera.manufacturer` (`make`), `lens` | `camera:"eos r5"`, `make:nikon` |
| `fnumber` (`aperture`), `exposure`, `iso`, `focal.length` | `fnumber:2.8`, `exposure:1/60`, `iso:>1600`. A bare `f/2.8` finds that aperture or a lens named with it |
| `place` (`city`), `state`, `country` | `country:japan` |
| `copyright.creator` (`creator`), `copyright.credit` (`credit`), `copyright.notice` (`copyright`), `copyright.source` (`source`), `copyright.url` | `creator:zac` |
| `duration` | `duration:>10m`, `duration:<1:30`, `duration:>1:00:00` |
| `size` | `size:>100mb`; also `kb`, `gb` and `tb` |
| `megapixels` (`mp`) | `mp:>20` |
| `bitrate`, `frame.rate` (`fps`), `bit.depth` (`bits`), `color.profile` (`color`), `hdr` | `fps:60` |
| `audio.codec`, `video.codec`, `audio.channels`, `audio.sample.rate`, `audio.sample.type` | `video.codec:hevc`, `audio.channels:"5.1 surround"`, `audio.sample.rate:48khz` |
| `encoder` | `encoder:handbrake` |
| `contents`, `system`, `game` | `contents:"ghostbusters"` finds a C64 disk holding that file |
| `tag`, `person`, `year` | Described above |

## Moving around

- While you type, **Up** and **Down** preview completions, **Tab** accepts one without running it, and **Enter** runs the search. **Esc** restores what you typed, and again the address you started from.
- **Alt+Up** broadens the search by one step: it drops the date, then the kind, then the other terms, then a folder level.
- **Alt+Left** and **Alt+Right** go back and forward through what you have looked at, selection included.
