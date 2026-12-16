<p align="center"><img src="assets/icon-512.png" width="128" height="128" alt="MuslimSalat"></p>

# MuslimSalat MCP server
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-muslimsalat-muslimsalat-mcp-4de4fa60/badge.svg)](https://www.tensorblock.co/mcp/servers/github-muslimsalat-muslimsalat-mcp-4de4fa60)


**Give any AI assistant accurate prayer times.** Ask for today's times, the next prayer, the Qibla, Ramadan, the Hijri date, calendar alarms and smart-home setups, from [muslimsalat.com](https://muslimsalat.com). The times follow **the local mosque's own timetable** wherever one is known. Free and open: there's no sign-in, it only reads, and it stores nothing.

| | |
|---|---|
| **Server address** | `https://mcp.muslimsalat.com` (also answers at `/mcp`) |
| **Transport** | [Model Context Protocol](https://modelcontextprotocol.io), Streamable HTTP, stateless |
| **Sign-in** | None |
| **Access** | Read-only: every tool has `readOnlyHint: true` |
| **Official MCP registry** | `com.muslimsalat/mcp` |
| **Plain JSON, no AI needed** | `https://mcp.muslimsalat.com/v1/times/{place}.json` ([see below](#smart-home-and-automation)) |

> **This repo is documentation only.** MuslimSalat runs the server; its code isn't here. Use this page to connect an assistant, build on the server, or let an AI agent learn how to use it. Questions, bugs and ideas are welcome in [Issues](../../issues).

---

## Connect in a minute

| Client | How |
|---|---|
| **Claude** (web, desktop, mobile) | Settings › Connectors › **Add custom connector**, paste `https://mcp.muslimsalat.com` |
| **Claude Code** | `claude mcp add --transport http muslimsalat https://mcp.muslimsalat.com` |
| **ChatGPT** | Settings › Apps & Connectors › turn on developer mode › add a connector with the address |
| **VS Code** (`.vscode/mcp.json`) | `{ "servers": { "muslimsalat": { "type": "http", "url": "https://mcp.muslimsalat.com" } } }` |
| **Cursor** (`~/.cursor/mcp.json`) | `{ "mcpServers": { "muslimsalat": { "url": "https://mcp.muslimsalat.com" } } }` |
| **Cline** | MCP Servers › Remote Servers, add `https://mcp.muslimsalat.com/mcp` (Streamable HTTP), or in the Cline CLI: `cline mcp add muslimsalat https://mcp.muslimsalat.com/mcp --transport streamableHttp --yes` |
| **Gemini CLI** | `gemini extensions install https://github.com/MuslimSalat/muslimsalat-mcp` |
| **Kiro** | [![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=muslimsalat&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.muslimsalat.com%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D), or MCP Servers › add a remote server with `https://mcp.muslimsalat.com/mcp` |
| **Home Assistant** | Add the address in the **Model Context Protocol** integration, so Assist can answer "when is Maghrib?" |
| **Anything else** | Any MCP client that supports remote servers over Streamable HTTP |

Then just ask: *"When is the next prayer in Manchester?"*

In ChatGPT and Claude, the answer can also show a **prayer-times card** and a **Qibla compass card**, with a **Play adhan** button the person can tap.

---

## Tools

| Tool | What it does | Main parameters |
|---|---|---|
| `get_prayer_times` | Fajr, sunrise, Dhuhr, Asr, Maghrib and Isha for a day, a week, the rest of a month or the rest of a year, with the Hijri date and the timetable used | `place`, `date`, `period` (`day`, `week`, `month`, `year`), `time_format`, `method`, `asr`, `country` |
| `get_next_prayer` | The current and next prayer with an exact countdown (and iftar and suhoor in Ramadan) | `place`, `at` |
| `get_qibla` | Qibla bearing from true north, compass point, distance to the Kaaba, and a live finder link | `place`, `country` |
| `get_ramadan` | Is it Ramadan, which day, days until it starts, suhoor and iftar, and optionally the whole month | `place`, `full_month` |
| `get_hijri_date` | The Hijri date for a day, the month name, and whether it's Ramadan | `date`, `place` |
| `list_calculation_methods` | The ~67 calculation methods and local mosque timetables | `query` (e.g. `london`, `karachi`, `isna`) |
| `search_place` | Which place a name resolves to, with coordinates, time zone and timetable | `query`, `country` |
| `plan_reminders` | Exact reminder times and wording ("10 min before each prayer") for 1–7 days | `place`, `minutes_before`, `prayers`, `days` |
| `get_calendar_links` | A calendar feed (week, month, year or Ramadan), optionally with an alarm before each prayer | `place`, `feed`, `alert_minutes` |
| `get_integration_setup` | Ready-to-paste setup for Home Assistant, Apple Shortcuts, n8n, Make, Zapier, IFTTT or the plain API | `target`, `place` |

**Prompts** the server offers: `todays_prayer_times`, `next_prayer`, `ramadan_planner`, `calendar_alerts`.

**`place`** is a city name (`London`) or `latitude,longitude` (`51.5074,-0.1278`). Coordinates are the most precise.

---

## For AI agents: rules to follow

The server sends these rules itself; here they are in full:

1. **Use the local mosque first.** Never send `method` or `asr` unless the person asks for one. Without them, MuslimSalat uses the local mosque's own timetable (for example Regent's Park Mosque for London). **Always say which timetable you used** (`timetable.name`).
2. **Check the place.** Names can be ambiguous ("Birmingham" can resolve to England when the person meant Alabama). Read `place.name` in the answer. If it's wrong, retry with `latitude,longitude` or ask the person. Never guess a place, and never use a server's IP address as someone's location.
3. **Times are local to `place.timezone`.** Each time comes as text (`"1:37 pm"`) and as an exact instant with its offset (`at`). Use those; don't convert time zones yourself.
4. **This server only reads.** It can't set an alarm, a timer or a notification, or play the adhan at prayer time. Say so plainly, then offer what works:
   - **Reminder times:** `plan_reminders`, plus your own reminders or scheduled tasks if you have them.
   - **A real alarm:** `get_calendar_links`, because the person's calendar app rings.
   - **The adhan:** the MuslimSalat apps, or the Play adhan button on the card.
   - **A daily message:** the `daily_task_prompt` text from `plan_reminders`.
5. **Ramadan and Hijri dates are calculated,** and local moon sighting can differ by a day. Suhoor ends at Fajr, and iftar is at Maghrib.

**Typical chains**

| The person asks | Calls |
|---|---|
| "When is Asr in London?" | `get_prayer_times(place="London")` |
| "How long until iftar?" | `get_next_prayer(place=...)` (adds iftar and suhoor in Ramadan) |
| "Prayer times in Birmingham, Alabama" | `search_place("Birmingham, AL", country="US")` → `get_prayer_times(place="33.5186,-86.8104")` |
| "Use the Hanafi Asr" | `get_prayer_times(place=..., asr="hanafi")` (only because they asked) |
| "Remind me 10 minutes before each prayer" | `plan_reminders(place=..., minutes_before=10)` + `get_calendar_links(place=..., alert_minutes=10)` |
| "Set up the adhan on my smart speaker" | `get_integration_setup(target="home_assistant", place=...)` |

---

## Try it without an AI

**curl:**

```bash
curl -s https://mcp.muslimsalat.com \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_qibla","arguments":{"place":"Toronto"}}}'
```

> Qibla from Toronto, ON, Canada is 55° from true north (NE); the Kaaba is 10,496 km (6,522 mi) away.

**Python** (the official [MCP SDK](https://github.com/modelcontextprotocol/python-sdk), `pip install mcp`, version 2):

```python
import asyncio
from mcp import ClientSession
from mcp.client.streamable_http import streamable_http_client

async def main():
    async with streamable_http_client("https://mcp.muslimsalat.com") as (read, write):
        async with ClientSession(read, write) as session:
            await session.initialize()
            result = await session.call_tool("get_next_prayer", {"place": "Manchester"})
            print(result.content[0].text)

asyncio.run(main())
```

> It is 12:45 am in Greater Manchester (Thursday 10 Dec). Isha began at 6:00 pm. Next: Fajr at 6:04 am, in 5 h 19 min. Timetable: Manchester Central Mosque.

**Part of a structured answer** (`get_next_prayer`, London):

```json
{"next": {"name": "Fajr", "time": "6:10 am", "at": "2026-12-10T06:10:00+00:00", "in_text": "5 h 26 min"},
 "hijri": {"text": "1 Rajab 1448", "is_ramadan": false},
 "place": {"name": "London, UK", "timezone": "Europe/London", "latitude": 51.508129, "longitude": -0.128005},
 "timetable": {"id": "regents-park", "name": "Regent's Park Mosque (London Central Mosque)"},
 "summary": "Next: Fajr 6:10 am (in 5 h 26 min), London, Regent's Park Mosque (London Central Mosque)"}
```

---

## Smart home and automation

Smart-home and automation tools can't hold a conversation, so they use plain addresses instead. None of them needs a key.

**Today's and tomorrow's times as JSON:**

```text
https://mcp.muslimsalat.com/v1/times/London.json
https://mcp.muslimsalat.com/v1/times/51.5081,-0.1280.json
https://mcp.muslimsalat.com/v1/times/51.5081,-0.1280.json?asr=hanafi     (or ?method=<id>)
```

Each prayer comes as text (`"maghrib": "3:54 pm"`) and as a timestamp (`"maghrib_at": "2026-12-10T15:54:00+00:00"`).

**Calendar feed with an alarm 10 minutes before each prayer:**

```text
https://muslimsalat.com/25.2644,55.3117/monthly.ics?alert=10     (webcal:// works too)
```

Apple Calendar keeps the feed's alarm. Google Calendar and Outlook mostly ignore it, so set the calendar's own notifications there.

**Home Assistant: play the adhan at Maghrib.** Ask the server for `get_integration_setup(target="home_assistant", place=...)` to get the full sensor setup, then:

```yaml
automation:
  - alias: Adhan at Maghrib
    triggers:
      - trigger: time
        at: sensor.prayer_maghrib
    actions:
      - action: media_player.play_media
        target:
          entity_id: media_player.living_room
        data:
          media_content_id: https://muslimsalat.com/audio/ahzan.mp3
          media_content_type: music
```

The same `get_integration_setup` tool gives ready steps for **Apple Shortcuts, n8n, Make, Zapier and IFTTT**. Those systems fetch the address on their own schedule, because MuslimSalat can't push to them. For the full public API, see [muslimsalat.com/api](https://muslimsalat.com/api).

---

## What you can build

The server gives an AI the right times for the right place; the AI does the talking. Possibilities are wide open:

- 🏠 **A home assistant that knows prayer.** "Hey, when is Maghrib?" gets a spoken answer, and the adhan plays on the living-room speaker at each prayer.
- 💡 **A smart home that follows the day.** Dim the lights at Maghrib, wake the house gently before Fajr, and pause the TV at the adhan.
- 🗣️ **Voice everywhere.** Phone assistants, car assistants and smart glasses can answer "how long until Asr?" with a countdown.
- 🌙 **A Ramadan companion.** Suhoor and iftar every day, a countdown to iftar, and a daily message for the whole family.
- 📅 **Calendars that ring.** Each prayer appears in Apple, Google or Outlook Calendar. Apple Calendar keeps the alarm before each prayer; in Google Calendar, turn on the calendar's own notifications.
- 🧭 **A travel helper.** Landing in a new city? Get the Qibla, the local mosque's times and the next prayer in one question.
- 💬 **Group bots.** Daily prayer times in a family WhatsApp or Telegram group, or in a community Discord.
- 🕌 **Mosque screens.** Display today's times and the next prayer, kept in step with the mosque's own timetable.
- 🏢 **Work calendars.** Block Jumu'ah and the prayer times automatically in a work calendar.
- 📖 **Together with the Quran.** Pair it with the [Global Quran MCP server](https://github.com/GlobalQuran/globalquran-mcp): "after Fajr, play Surah Yasin", or "a juz a day in Ramadan, with the iftar countdown".

**How a voice answer flows:**

```text
Person speaks → speech-to-text → AI model ──calls──▶ mcp.muslimsalat.com
                                     ◀──times, place, timetable──┘
             AI answers → text-to-speech → speaker   (and Home Assistant plays the adhan at the time)
```

---

## Good to know

- **Times are a guide:** confirm with your own mosque. Near the poles some times don't exist, and the answer says so rather than inventing them.
- **Free to use,** with a fair-use limit per address.
- **No sign-in, nothing stored.** See the [privacy page](https://muslimsalat.com/privacy) and the [terms](https://muslimsalat.com/terms).

## More from MuslimSalat

- 🌐 [muslimsalat.com](https://muslimsalat.com) and its [public API](https://muslimsalat.com/api)
- 📱 MuslimSalat apps for phones, watches, computers and headsets: see the [MuslimSalat organization](https://github.com/MuslimSalat)
- 📖 Sister project: [Global Quran MCP server](https://github.com/GlobalQuran/globalquran-mcp) for Quran text, translations and recitation

**Support:** [open an issue](../../issues) or email info@muslimsalat.com.

## License

This documentation is licensed under [Apache 2.0](LICENSE). The "MuslimSalat" name and logo are not part of that license.
