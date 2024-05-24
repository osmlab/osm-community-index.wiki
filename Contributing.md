*If you don't understand the explanation below, feel free to [post an Issue](https://github.com/osmlab/osm-community-index/issues/new) to describe your community resources. That page contains some pointers to help you fill in all the info we need. You do need [a Github account](https://github.com/join) to be able to post an Issue.*

There are 2 kinds of files in this project:

* Under `resources/` there are `.json` files to describe the community resources
* Under `features/` there are custom `.geojson` files

&nbsp;

## tl;dr

To add your community resource to the index:

* Add resource `.json` files under the `resources/` folder
  * Each file contains info about what the resource is (slack, forum, mailinglist, facebook, etc.)
  * Each file also contains info about which locations the resource is active. The locations can be country or region codes, points, or custom `.geojson` files in the `features/*` folder.
  * You can copy and change an existing file to get started.
* run `npm install`
* run `npm run test`
  * This will check the files for errors and make them pretty.
  * If you don't have Node installed, you can skip this step and we will do it for you.
* If there are no errors, submit a pull request.


&nbsp;

## Resource Files

These are `*.json` files found under the `resources/` folder.
Each resource file contains a single JSON object with information about the community resource.

Resource files look like this:

```js
{
  "id": "OSM-US-Slack",
  "type": "slack",
  "locationSet": {"include": ["us"]},
  "languageCodes": ["en"],
  "order": 4,
  "strings": {
    "community": "OpenStreetMap US",
    "description": "All are welcome! Sign up at {signupUrl}",
    "signupUrl": "https://slack.openstreetmap.us/",
    "url": "https://osmus.slack.com"
  },
  "contacts": [
    {"name": "Barney Rubble", "email": "b@rubble.com"}
  ],
  "events": [
    {
      "id": "mappingusa2022",
      "i18n": true,
      "name": "Mapping USA 2022",
      "description": "This virtual event is a celebration of all things OpenStreetMap and our community. This year, we will take a virtual road trip through OpenStreetMap across the United States.",
      "where": "online",
      "when": "2022-nov-10",
      "url": "https://pretix.eu/openstreetmapus/wcna-mappingusa/"
    }
  ]
}
```

Here are the properties that a resource file can contain:

* __`id`__ - (required) A unique identifier for the resource.
* __`locationSet`__ - (required) Where the community resource is active ([see below for details](#locationset-required)).
* __`type`__ - (required) Type of community resource ([see below for list](#type-required-account-optional)).
* __`account`__ - (optional) String containing the account information (e.g. `talk-af`)
* __`languageCodes`__ - (optional) Array of [two letter](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) or [three letter](https://en.wikipedia.org/wiki/List_of_ISO_639-3_codes) codes for languages spoken by this community
* __`order`__ - (optional) When several resources with same geography are present, this adjusts the display order (default = 0, higher numbers display more prominently)
* __`strings`__ - (required) Text strings describing this resource ([see below for details](#strings-required)).
* __`contacts`__ - (optional) Contact information for people who are responsible for the resource ([see below for details](#contacts-optional)).
* __`events`__ - (optional) Upcoming events that the resource wants to promote ([see below for details](#events-optional)).

&nbsp;

### `locationSet` (required)

Each item requires a `locationSet` to define where the resource is available.  You can define the `locationSet` as an Object with `include` and `exclude` properties:

```js
"locationSet": {
  "include": [ Array of locations ],
  "exclude": [ Array of locations ]
}
```

The "locations" can be any of the following:

- Strings recognized by the [country-coder library](https://github.com/ideditor/country-coder#readme).<br/>
  These include [ISO 3166-1 2 or 3 letter country codes](https://en.wikipedia.org/wiki/List_of_countries_by_United_Nations_geoscheme), [UN M.49 numeric codes](https://en.wikipedia.org/wiki/UN_M49), and supported Wikidata QIDs.<br/>
  _Examples: `"de"`, `"001"`, `"conus"`, `"gb-sct"`, `"Q620634"`_<br/>
  👉 A current list of supported codes can be found at <https://ideditor.codes>

- Filenames for custom `.geojson` features. If you want to use your own features, you need to add them under the `features/*` folder of this project (see [Feature Files](Feature-Files) for details)<br/>
  Each `Feature` must have an `id` that ends in `.geojson`.<br/>
  _Examples: `"de-hamburg.geojson"`, `"new_jersey.geojson"`_

- Circular areas defined as `[longitude, latitude, radius?]` Array.<br/>
  Radius is specified in kilometers and is optional. If not specified, it will default to a 25km radius.<br/>
  _Examples: `[8.67039, 49.41882]`, `[-88.3726, 39.4818, 32]`_


**`locationSet` Tips:**
- The M49 code for the whole world is `"001"`
- A current list of supported codes can be found at <https://ideditor.codes>
- You can view examples and learn more about working with `locationSets` in the [@ideditor/location-conflation](https://github.com/ideditor/location-conflation/blob/main/README.md) project.
- You can test locationSets on this interactive map:  https://ideditor.github.io/location-conflation/

&nbsp;

### `type` (required), `account` (optional)

Each resource must have a `type`.  The following values are supported:

Type | Icon | Description
:--- | :--- | :----------
 `aparat` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/aparat.svg"/> </sub> | An [Aparat](https://www.aparat.com/) video channel.<br/>`account` should contain the channel name.
 `discord` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/discord.svg"/> </sub> | A [Discord](https://discordapp.com/) chat server.<br/>`account` should contain the server name.
 `discourse` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/discourse.svg"/> </sub> | A [Discourse](https://www.discourse.org/) forum.<br/>For forums hosted on https://community.openstreetmap.org, `account` should contain the forum identifier number or string.
 `facebook` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/facebook.svg"/> </sub> | A [Facebook](https://facebook.com) group/account.<br/>`account` should contain the group/account name.
 `fediverse` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/fediverse.svg"/> </sub> | A generic social website that shares its content via federation, see [Fediverse](https://en.wikipedia.org/wiki/Fediverse) for examples.
 `forum` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/forum.svg"/> </sub> | A generic web forum.
 `github` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/github.svg"/> </sub> | A [GitHub](https://github.com) organization.<br/>`account` should contain the organization name.
 `gitlab` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/gitlab.svg"/> </sub> | A [GitLab](https://gitlab.com) organization.<br/>`account` should contain the organization name.
 `group` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/group.svg"/> </sub> | A generic non-OpenStreetMap local group with a `url` (e.g. [Maptime](http://maptime.io/) chapter).
 `instagram` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/instagram.svg"/> </sub> | An [Instagram](https://instagram.com) account.<br/>`account` should contain account name.
 `irc` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/irc.svg"/> </sub> | An IRC channel.<br/>`url` should be a clickable web join link, server details can go in `description`.<br/>`account` should contain the channel name (without leading '#').
 `linkedin` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/linkedin.svg"/> </sub> | A [LinkedIn](https://linkedin.com) organization.<br/>`account` should contain the organization name.
 `mailinglist` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/mailinglist.svg"/> </sub> | A mailing list.<br/>`url` should be a link to the listinfo page, e.g. `https://lists.openstreetmap.org/listinfo/talk-et`.<br/>`account` should contain the mailing list name (e.g. 'talk-et').
 `mastodon` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/mastodon.svg"/> </sub> | A [Mastodon](https://joinmastodon.org/) account.<br/>`url` should be a link to the server and account page, e.g. `https://en.osm.town/@osm_be`
 `matrix` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/matrix.svg"/> </sub> | A [Matrix](https://matrix.org/) chat, e.g. [Riot Chat](https://matrix.org/docs/projects/client/riot.html).<br/>For resources available via the `matrix.org` server, `account` should contain the room or community identifier (with leading '#' or '+' as needed).
 `meetup` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/meetup.svg"/> </sub> | A [Meetup](https://www.meetup.com/) group.<br/>`account` should contain the group account name.
 `newsletter` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/newsletter.svg"/> </sub> | A newsletter that people can subscribe to.<br/>`url` should link to information about the newsletter.
 `osm` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/osm.svg"/> </sub> | A url for an OpenStreetMap group.
 `osm-lc` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/osm-lc.svg"/> </sub> | A url for an official OpenStreetMap [Local Chapter](https://wiki.openstreetmap.org/wiki/Foundation/Local_Chapters).
 `reddit` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/reddit.svg"/> </sub> | A subreddit on [Reddit](http://reddit.com).<br/>`account` should contain the subreddit name (without leading '/r/').
 `signal` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/signal.svg"/> </sub> | A [Signal](https://signal.org/) group chat.<br/>`url` should contain the Group link.
 `slack` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/slack.svg"/> </sub> | A [Slack](https://slack.com) workspace.<br/>`url` should link to the workspace itself, and `signupUrl` can link to an inviter service (see example above).
 `telegram` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/telegram.svg"/> </sub> | A [Telegram](https://telegram.org/) channel/group.<br/>`account` should contain the channel/group name.
 `threads` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/threads.svg"/> </sub> | A [Threads](https://threads.net) account.<br/>`account` should contain account name (without leading '@').
 `tiktok` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/tiktok.svg"/> </sub> | A [TikTok](https://tiktok.com) account.<br/>`account` should contain account name (without leading '@').
 `twitter` or `x` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/x.svg"/> </sub> | An [𝕏](https://twitter.com) account.<br/>`account` should contain account name (without leading '@').<br/>Note that `twitter` and `x` types do the same thing.  It doesn't matter which one you use.
 `url` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/url.svg"/> </sub> | A generic catchall for anything with a `url`.
 `wiki` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/wiki.svg"/> </sub> | An OpenStreetMap [WikiProject page](https://wiki.openstreetmap.org/wiki/List_of_territory_based_projects)
 `xmpp` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/xmpp.svg"/> </sub> | An XMPP/Jabber channel.<br/>`url` should be a clickable web join link, server details can go in `description`.
 `youthmappers` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/youthmappers.svg"/> </sub> | A [YouthMappers](https://www.youthmappers.org/) chapter.
 `youtube` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/youtube.svg"/> </sub> | A [YouTube](https://youtube.com) channel.<br/>`account` should contain the channel name.
 `zulip` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/zulip.svg"/> </sub> | A [Zulip](https://zulip.com/) group chat.<br/>`url` should contain the group chat link.

&nbsp;

### `strings` (required)

The `strings` object contains text strings that describe the community resource.
Strings should be supplied in US English, and they will be sent to Transifex for translation to other languages.
(see [Translations](Translations))

```js
"strings": {
  "community": "OpenStreetMap US",
  "communityID": "openstreetmapus",
  "description": "All are welcome! Sign up at {signupUrl}",
  "signupUrl": "https://slack.openstreetmap.us/",
  "url": "https://osmus.slack.com"
}
```

Properties:
* __`community`__ - (optional) Display name for the community (e.g. "OpenStreetMap Ethiopia")
* __`communityID`__ - (generated - do not edit) A simplified version of the name, used as a translation key (e.g. "openstreetmapethiopia")
* __`name`__ - (optional) Display name for this community resource (e.g. "OpenStreetMap Ethiopia on Facebook")
* __`description`__ - (optional) One line description of the community resource
* __`extendedDescription`__ - (optional) Longer description of the community resource
* __`url`__ - (optional) A url link to visit the community resource
* __`signupUrl`__ - (optional) A url link to sign up for the community resource

Also, all string properties support the following _replacement tokens_:

* __`{account}`__ - Will be replaced with the `account` value<br/>
(e.g. "The {account} mailing list" -> "The talk-et mailing list")
* __`{community}`__ - Will be replaced with the `community` value<br/>
(e.g. "{community} on Facebook" -> "OpenStreetMap Ethiopia on Facebook")
* __`{url}`__ - Will be replaced with the `url` value<br/>
(e.g. "Visit {url} to learn more" -> "Visit `http://example.com` to learn more ")
* __`{signupUrl}`__ - Will be replaced with the `signupUrl` value<br/>
(e.g. "Signup at {signupUrl}" -> "Sign up at `http://example.com` ")


#### String Defaults

Most resource types support _default string values_.  These can be found in [`defaults.json`](https://github.com/osmlab/osm-community-index/blob/main/defaults.json), for example:
```js
"facebook": {
  "name": "{community} on Facebook",
  "description": "Join our community on Facebook",
  "url": "https://facebook.com/{account}"
},
"mailinglist": {
  "name": "{account} Mailing List",
  "description": "The official mailing list for {community}",
  "url": "https://lists.openstreetmap.org/listinfo/{account}"
},
…
```

Although all string properties are optional, **each resource must be able to resolve a `name`, `description`, and `url`**, either by specifying these strings directly or generating them from default values and replacement tokens.

&nbsp;

### `contacts` (optional)

Each community resource should have at least one contact person. This is optional.

```js
"contacts": [
  {"name": "Barney Rubble", "email": "b@rubble.com"}
],
```

Properties:
* __`name`__ - (required) The contact person's name
* __`email`__ - (required) The contact person's email address

&nbsp;

### `events` (optional)

Resources may have upcoming events. These are optional.

```js
"events": [
  {
    "id": "mappingusa2022",
    "i18n": true,
    "name": "Mapping USA 2022",
    "description": "Join us for a free virtual conference in celebration of the Wiki and OpenStreetMap communities across North America!",
    "where": "online",
    "when": "2022-nov-10",
    "url": "https://pretix.eu/openstreetmapus/wcna-mappingusa/"
  }
]
```

Properties:
* __`i18n`__ - (optional) if true, `name`, `description` and `where` will be translated
* __`id`__ - (required if `i18n=true`) A unique identifier for the event
* __`name`__ - (required) Name of the event
* __`description`__ - (required) One line description of the event
* __`where`__ - (required) Where the event is
* __`when`__ - (required) When the event is (Should be a string parseable by Date.parse, and assumed to be local time zone for the event)
* __`url`__ - (optional) A url link for the event

