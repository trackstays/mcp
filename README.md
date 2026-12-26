# TrackStays MCP server

[TrackStays](https://trackstays.com) keeps your hotel bookings in one timeline and reminds you before free cancellation ends. This MCP server lets Claude, ChatGPT, Cursor and other AI apps use your stays.

Ask "Which of my hotels can I still cancel for free this month?" and get each hotel with its deadline in hotel time.

- **Server:** `https://trackstays.com/mcp`
- **Transport:** Streamable HTTP
- **Sign-in:** OAuth 2.1. There is no API key. You can create a free account when you sign in.
- **Setup guide:** [trackstays.com/mcp](https://trackstays.com/mcp)

The server is hosted, so there is nothing to install or run on your computer. This repository holds the public manifests, agent skills and documentation. It does not hold the server code.

## Connect

The [setup guide](https://trackstays.com/mcp) has the steps for Claude, Claude Code, ChatGPT and Cursor. Any other app that supports remote MCP servers with OAuth needs only the server address.

This repository is also a plugin for Claude Code, Cursor, Codex, Grok and Gemini CLI. The plugin adds the server and the skills below. In Claude Code:

```
/plugin install trackstays --marketplace trackstays/mcp
```

## Questions to try

- Which of my hotels can I still cancel for free this month?
- Do I hold two hotels for the same night, and which one can I still cancel?
- What is my next cancellation deadline, in hotel time?
- Save this hotel confirmation to TrackStays.
- Where am I staying in March, and what is the confirmation code?
- Which of my free nights expire soon?
- How many hotel nights do I have this year?

## Tools

These tools only read data. They need the `read` scope.

| Tool | What it does |
|---|---|
| `list_cancellation_deadlines` | Shows which stays you can still cancel for free, and until when |
| `list_double_bookings` | Finds nights where you hold bookings at two different hotels |
| `list_stays` | Lists your stays by date, hotel, city or confirmation code |
| `get_stay` | Gets all saved details of one stay |
| `get_stay_stats` | Counts your completed stays, nights and countries, and your nights toward elite status |
| `get_wallet` | Shows your points balances, free nights and travel credits, soonest expiry first |
| `get_account` | Shows your account, reminder settings and private forwarding address |
| `get_calendar_feed` | Gets the private calendar link for your stays |

These tools change your TrackStays data. They also need the `write` scope.

| Tool | What it does |
|---|---|
| `add_stay` | Saves a hotel booking that you already made |
| `import_stay` | Saves a stay from the text of a hotel confirmation |
| `update_stay` | Changes a saved stay, or marks it as cancelled |
| `remove_stay` | Permanently deletes a stay from TrackStays |
| `set_reminders` | Turns the free cancellation reminders on or off |
| `save_points_balance` | Saves a points balance and elite status for a hotel program |
| `save_travel_credit` | Saves a free night, suite upgrade or travel credit |
| `remove_wallet_item` | Permanently deletes an item from the wallet |

## Skills

| Skill | What it does |
|---|---|
| [`setup`](skills/setup/SKILL.md) | Connects your account and saves your first stay |
| [`check-cancellation-deadlines`](skills/check-cancellation-deadlines/SKILL.md) | Finds what you can still cancel for free, and until when |
| [`add-hotel-stays`](skills/add-hotel-stays/SKILL.md) | Saves bookings from confirmations, files or your own words |
| [`review-hotel-year`](skills/review-hotel-year/SKILL.md) | Sums up your hotel nights and elite progress |

In Claude Code, `/trackstays:deadlines` shows your free cancellation deadlines.

## Limits

- TrackStays holds only the stays that you save. It does not search for hotels or show live prices.
- TrackStays does not make, change or cancel a booking. To cancel, contact the hotel or the site where you booked.
- Check the terms in your confirmation before you rely on a deadline.
- You type in the points balances yourself. TrackStays does not read them from the hotel programs.

## Your data

An AI app gets access only after you approve it on the TrackStays sign-in page. The page shows if the app asks to read only, or also to make changes. You can disconnect an app at any time in [Settings](https://trackstays.com/settings). Read the [privacy page](https://trackstays.com/privacy) for more.

## For developers

- [Server card](https://trackstays.com/.well-known/mcp.json)
- [Protected resource metadata](https://trackstays.com/.well-known/oauth-protected-resource/mcp) and [authorization server metadata](https://trackstays.com/.well-known/oauth-authorization-server)
- [Sign-in guide for agents](https://trackstays.com/auth.md)
- [OpenAPI document](https://trackstays.com/openapi.json)
- [llms.txt](https://trackstays.com/llms.txt)

| File | Purpose |
|---|---|
| `server.json` | Manifest for the MCP Registry |
| `.claude-plugin/` | Claude Code plugin and marketplace entry |
| `.cursor-plugin/`, `.codex-plugin/`, `.grok-plugin/` | Plugin manifests for Cursor, Codex and Grok |
| `gemini-extension.json` | Gemini CLI extension |
| `.mcp.json`, `mcp.json` | The server address in the two formats that clients read. Change both together. |

## More travel apps from the same team

| App | Use it for |
|---|---|
| [Award Travel Finder](https://awardtravelfinder.com/?utm_source=trackstays&utm_medium=cross-promo) | Award flights and points |
| [FlightSeatmap](https://flightseatmap.com/?utm_source=trackstays&utm_medium=cross-promo) | The best seat on your flight |
| [FlightQueue](https://flightqueue.com/?utm_source=trackstays&utm_medium=cross-promo) | Airport security waits and delays |
| [Airport Lounge List](https://airportloungelist.com/?utm_source=trackstays&utm_medium=cross-promo) | Airport lounges that you can use |
| [SeatWiFi](https://seatwifi.com/?utm_source=trackstays&utm_medium=cross-promo) | In-flight Wi-Fi by airline and aircraft |
| [Wingman](https://flightwingman.com/?utm_source=trackstays&utm_medium=cross-promo) | Live flight status, delays and gates |

## Support

Open an issue here, or email [support@trackstays.com](mailto:support@trackstays.com). Do not put booking details in an issue, because issues are public.

[Help](https://trackstays.com/support) · [Privacy](https://trackstays.com/privacy) · [Terms](https://trackstays.com/terms)

## License

MIT for the files in this repository. See [LICENSE](LICENSE).
