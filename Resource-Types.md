Each resource must have a `type` value. The `type` mostly controls what icon and default text that the resource can use.

Some resource types also expect a `account` property.

Here is the current list of supported resource types:

Type | Icon | Description
:--- | :--- | :----------
 `aparat` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/aparat.svg"/> </sub> | An [Aparat](https://www.aparat.com/) video channel.<br/>`account` should contain the channel name.
 `bluesky` | <sub><img width="30" src="https://cdn.jsdelivr.net/gh/osmlab/osm-community-index@main/dist/img/bluesky.svg"/> </sub> | A [Bluesky](https://bsky.app) account.<br/>`account` should contain account handle, including domain (without leading '@', e.g. 'openstreetmap.bsky.social').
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

