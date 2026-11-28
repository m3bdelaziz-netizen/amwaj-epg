# Amwaj EPG

EPG (XMLTV) guides for the [Amwaj IPTV app](https://github.com/m3bdelaziz-netizen/iptv-rerun), built with the [iptv-org/epg](https://github.com/iptv-org/epg) grabbers and rebuilt automatically every 12 hours. Each guide covers 5 days of programmes.

## Add to Amwaj

In Amwaj: **Settings → Guide & Ratings → EPG URL (XMLTV) → Add EPG URL**, and paste one (or all) of these links:

| Guide | Channels | Link |
|---|---|---|
| OSN | 80 | `https://raw.githubusercontent.com/m3bdelaziz-netizen/amwaj-epg/main/osn.com.xml` |
| MBC | 71 | `https://raw.githubusercontent.com/m3bdelaziz-netizen/amwaj-epg/main/shahid.mbc.net.xml` |
| Egyptian channels | 103 | `https://raw.githubusercontent.com/m3bdelaziz-netizen/amwaj-epg/main/elcinema.com.xml` |
| beIN Entertainment | 71 | `https://raw.githubusercontent.com/m3bdelaziz-netizen/amwaj-epg/main/bein.com.xml` |

## Notes

- **beIN Sports is intentionally not here** — use the public guide at <https://al7omed.github.io/bein-epg/guide.xml> for that.
- **Rotana:** rotana.net blocks the scraper (HTTP 403), so there is no dedicated Rotana guide. 6 Rotana channels (Drama, Cinema Egypt, Cinema KSA, Classic, Comedy, Khalijia) are covered by the Egyptian guide instead. Still missing: Rotana Clip, Al Resalah, LBC.
- **beIN Entertainment** uses a fixed channels file (`channels/bein.com_ar.channels.xml`) because the stock one has empty `xmltv_id` for beIN Series 2 and beIN Drama, which made the grabber skip them.
- Amwaj matches programmes by channel tvg-id first, then by channel name, so guides work even when ids differ.
