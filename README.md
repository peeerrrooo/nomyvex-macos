# Nomyvex
Universal Proxy Client for MacOS.

Supported procotols:
- Vless (Xray)
- NaiveProxy
- Mieru
- Brook
- TrustTunnel
- AnyTLS
- Amnezia Wireguard (v3.1)

Supported routing:
- Mihimo routing and Mihimo .mrs files
- Auto build .mrs files to Xray .dat files

## Deep Links

One `nomyvex://import` link can add subscriptions, add and enable routing, and change settings. Open the link on a phone or computer where the app is installed: from a chat, a browser, a QR code, or by pasting it in the app. This works both when the app is closed and when it is already open.

Before it changes anything, the app shows exactly what the link will bring. Everything is selected until you clear what you do not want. Apply changes only what is selected. Cancelling or closing changes nothing. A subscription with the same address, a setting with the same value, and routing that is already active in the same form do not appear in the list. If there is nothing to change, the app says so.

### What the link looks like

```text
nomyvex://import?data=<JSON encoded as base64url>
```

`data` holds JSON. The `version` field is required and equals `1`. Subscriptions, routing, and settings are each optional, but at least one part is required. An unknown top-level field rejects the whole link.

```json
{
  "version": 1,
  "subscriptions": [{ "url": "https://example.com/sub", "name": "Work" }],
  "routing": {
    "name": "Russia",
    "rules": [
      { "kind": "domain-suffix", "action": "direct", "value": "ru" },
      { "kind": "domain-suffix", "action": "direct", "value": "su" },
      { "kind": "domain-suffix", "action": "direct", "value": "xn--p1ai" }
    ],
    "sources": [
      {
        "kind": "domain",
        "action": "direct",
        "url": "https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/geo/geosite/category-ru.mrs",
        "name": "RU domains"
      },
      {
        "kind": "ip",
        "action": "direct",
        "url": "https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/geo/geoip/ru.mrs",
        "name": "RU addresses"
      }
    ]
  },
  "settings": { "ping-timeout": 8, "language": "ru", "group-by": "protocol" }
}
```

### Subscriptions

A link may contain up to 20 subscriptions. Each one has an `http://` or `https://` address and an optional name. The name means the same thing as `#name` at the end of a subscription address. A subscription that is already in the app is skipped.

### Routing

A link carries only a full profile: a name, rules, and lists.

A rule is a kind (`domain-suffix`, `domain`, or `ip-cidr`), an action (`direct`, `proxy`, or `block`), and a value. A list is a kind (`domain` or `ip`), an action, an `https` address on a public host, and a name of up to 60 characters. The profile is saved and enabled once the lists have been downloaded. A profile with the same name and the same rules and lists is only enabled. If the rules or lists differ, the profile is updated and enabled. A list that failed to download is taken from another profile with the same address. If no such list exists, routing is not enabled.

#### Russia

```json
{
  "name": "Russia",
  "rules": [
    { "kind": "domain-suffix", "action": "direct", "value": "ru" },
    { "kind": "domain-suffix", "action": "direct", "value": "su" },
    { "kind": "domain-suffix", "action": "direct", "value": "xn--p1ai" }
  ],
  "sources": [
    {
      "kind": "domain",
      "action": "direct",
      "url": "https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/geo/geosite/category-ru.mrs",
      "name": "RU domains"
    },
    {
      "kind": "ip",
      "action": "direct",
      "url": "https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/geo/geoip/ru.mrs",
      "name": "RU addresses"
    }
  ]
}
```

#### China

```json
{
  "name": "China",
  "rules": [
    { "kind": "domain-suffix", "action": "direct", "value": "cn" },
    { "kind": "domain-suffix", "action": "direct", "value": "xn--fiqs8s" },
    { "kind": "domain-suffix", "action": "direct", "value": "xn--fiqz9s" }
  ],
  "sources": [
    {
      "kind": "domain",
      "action": "direct",
      "url": "https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/geo/geosite/cn.mrs",
      "name": "CN domains"
    },
    {
      "kind": "ip",
      "action": "direct",
      "url": "https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/geo/geoip/cn.mrs",
      "name": "CN addresses"
    }
  ]
}
```

#### Iran

```json
{
  "name": "Iran",
  "rules": [
    { "kind": "domain-suffix", "action": "direct", "value": "ir" },
    { "kind": "domain-suffix", "action": "direct", "value": "xn--mgba3a4f16a" }
  ],
  "sources": [
    {
      "kind": "domain",
      "action": "direct",
      "url": "https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/geo/geosite/category-ir.mrs",
      "name": "IR domains"
    },
    {
      "kind": "ip",
      "action": "direct",
      "url": "https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/geo/geoip/ir.mrs",
      "name": "IR addresses"
    }
  ]
}
```

### Settings

The `settings` object is optional, and so is every field inside it. You can pass any subset. A missing key does not change a value that is already saved, and it does not put the default back. An invalid value or an unknown key rejects the whole link.

“Default” below is the value of a fresh install, until it is changed in the app or by a link.

| Setting | What it is | Default | What you can pass |
| --- | --- | --- | --- |
| `ping-site` | Address the app uses to check a server | `https://www.gstatic.com/generate_204` | an `http` or `https` address |
| `ping-timeout` | How many seconds to wait for a reply when checking | 10 seconds | an integer from 5 to 30 |
| `ping-parallelism` | How many servers to check at once | 50 | an integer from 1 to 200 |
| `ping-retries` | How many times to repeat a check after a failure | 1 | an integer from 0 to 10 |
| `reconnect-attempts` | How many times to reconnect | 3 | an integer from 0 to 5; `0` turns reconnecting off |
| `reconnect-interval` | Pause between tunnel probes | 10 seconds | an integer from 1 to 60 |
| `user-agent` | How the app identifies itself in network requests | `nomyvex/<app version>` | a string of up to 256 characters; `""` restores the default |
| `headers` | Custom headers on network requests | an empty list | up to 20 items, each value up to 1024 characters; the list replaces the current one entirely |
| `device-data` | Send headers that carry device data | on | `true` or `false` |
| `device-headers` | Which device data to send, and under which name | `x-hwid` (hwid), `x-device-os` (os), `x-ver-os` (os-version), `x-device-model` (model), all on | up to 20 `{ "name", "source" }` items; the list replaces the current one entirely |
| `subscription-data` | Read headers from the subscription response | on | `true` or `false` |
| `response-headers` | Which response headers to read, and what for | the six names in the section below, all on | up to 20 `{ "name", "purpose" }` items; the list replaces the current one entirely |
| `language` | Interface language | `system` | `en`, `ru`, `zh`, `fa`, or `system` |
| `theme` | Appearance | `system` | `system`, `light`, or `dark` |
| `group-by` | How to group servers | `none` | `none`, `country`, `protocol`, or `both` (country outside, protocol inside). The keys `group-by-protocol` and `group-by-country` reject the link |
| `protocol-order` | Order of protocols in the list | vless, naiveproxy, mieru, brook, trusttunnel, anytls, amneziawg | all seven once each, or `"reset"` |
| `routing-auto-update` | Update routing files automatically | on | `true` or `false` |
| `routing-interval` | How many hours between routing-file updates | 24 hours | an integer from 1 to 720; applies while routing auto-update is on |
| `subscription-auto-update` | Update subscriptions automatically | on | `true` or `false` |
| `subscription-interval` | How many hours between subscription updates | 24 hours | an integer from 1 to 720; applies while subscription auto-update is on |
| `auto-balancing` | Show auto-balancing | off | `true` or `false`. This shows the section; it does not pick a server when the connection drops |
| `auto-balancing-by-ping` | In auto-balancing, pick a server by the check | on | `true` or `false` |
| `fastest` | Show the “fastest” item | off | `true` or `false` |

An empty `headers`, `device-headers`, or `response-headers` list is what clears the set. Passing the key is not the same as omitting it.

#### Protocol order

By default the protocols go in this order: vless, naiveproxy, mieru, brook, trusttunnel, anytls, amneziawg. A link must include all seven, each once, in the order they should be shown. Omitting one, repeating one, or using an unknown name rejects the link. `"reset"` restores the default order.

```json
{
  "version": 1,
  "settings": {
    "protocol-order": ["mieru", "amneziawg", "vless", "anytls", "naiveproxy", "brook", "trusttunnel"]
  }
}
```

#### Custom request headers

`headers` are extra headers sent with every network request. An item is a `"Name:value"` string or an object `{ "name", "value" }`; the two forms can be mixed. The list replaces the current one entirely. A name has no spaces, a value is at most 1024 characters, and there are at most 20 items. The default list is empty.

```json
{
  "version": 1,
  "settings": {
    "headers": ["X-Token:abc123", { "name": "X-Env", "value": "prod" }]
  }
}
```

When the same name appears more than once, the later header replaces the earlier one.

1. Subscription requests only, so a stale cached response is not reused: `Cache-Control: no-cache`, `Pragma: no-cache`, `If-None-Match: "nomyvex"`.
2. Enabled device-data headers with a non-empty value, in set order. Also subscription requests only.
3. `User-Agent`. By default this is `nomyvex/<app version>`. An empty string in the link restores that value.
4. The custom `headers` list, on every network request. An item with the same name replaces User-Agent, a device header, and the three cache-bypass headers.

#### Device data

`device-headers` are headers whose value the app takes from the device, not from the link. An item is `{ "name", "source" }`. The list replaces the current one entirely, so an empty list clears it. A name is not repeated regardless of case, and there are at most 20 items. The source value is not placed in the link. A source with no value is not sent on the request.

`source`: `hwid`, `os`, `os-version`, `model`, `brand`, `manufacturer`, `device-type`, `app-version`, `language`, `timezone`.

By default the whole set is on and is sent on the subscription request in this order: `x-hwid` (`hwid`), `x-device-os` (`os`), `x-ver-os` (`os-version`), `x-device-model` (`model`). The other sources stay out of the set until you or a link add them.

`device-data` is applied after this set. Sending is on by default. `true` turns every header in the set on. `false` turns them off.

```json
{
  "version": 1,
  "settings": {
    "device-headers": [
      { "name": "x-hwid", "source": "hwid" },
      { "name": "x-device-os", "source": "os" }
    ],
    "device-data": true
  }
}
```

#### Subscription response headers

`response-headers` are headers the app reads from the subscription response and does not send on the request. An item is `{ "name", "purpose" }`. The list replaces the current one entirely, so an empty list clears it. A name is not repeated regardless of case, and there are at most 20 items. Any other purpose rejects the whole link. The values of these headers are not part of the link.

`purpose`:

- `title` — the subscription title
- `support` — the support site
- `web-page` — the “open in browser” page
- `favorites` — favorite servers

By default the whole set is on and is read in this order:

1. `content-disposition` — title
2. `announce` — title
3. `profile-title` — title
4. `support-url` — support site
5. `profile-web-page-url` — open in browser
6. `subscription-favorite-servers` — favorite servers

A name that is off is not read. `subscription-data` is applied after the set. Reading is on by default. `true` turns every header in the set on. `false` turns reading off entirely.

For one purpose, custom names (names that are not in the list above) come first, in set order, then the standard ones. For the title, the standard names are read as `content-disposition`, then `announce`, then `profile-title`.

The subscription name in the list is taken as follows:

1. The name a person set.
2. The `#` fragment in the subscription address.
3. Custom title headers, in set order.
4. `content-disposition`.
5. `announce`.
6. `profile-title`.

The first non-empty value is used. The support site and the page take the first `http` or `https` address in the same order: custom names, then `support-url` or `profile-web-page-url`. Favorites collect names from every enabled header of that purpose; custom names come before `subscription-favorite-servers`.

A title, support, or page value is read as `base64:…` when it starts that way, and as `filename` or `filename*` when those are `;`-separated fields. A title also accepts a base64 record without the prefix, and a list-file extension is cut from the end: `.txt`, `.json`, `.yml`, `.yaml`, `.conf`, `.sub`. Favorites are comma-separated names, or `base64:` followed by a JSON array of strings. For favorites, `filename` fields and a base64 record without the prefix are not used, and an extension in a name is kept.

A custom set replaces the default set entirely. In the example below the title is read from the custom `x-title` first: that name is not in the standard list, so it comes before the standard names. Then come `content-disposition` and `announce`. Favorites are read from `x-fav`.

```json
{
  "version": 1,
  "settings": {
    "response-headers": [
      { "name": "content-disposition", "purpose": "title" },
      { "name": "announce", "purpose": "title" },
      { "name": "x-title", "purpose": "title" },
      { "name": "x-fav", "purpose": "favorites" }
    ],
    "subscription-data": true
  }
}
```

### When the link is rejected

An invalid value, an unknown key, a version other than `1`, or a damaged `data` record rejects the whole link. Subscriptions, routing, and settings already in the app stay as they are. A missing field does not by itself spoil the link: it leaves what is already saved.
