# Cedar Sanctuary and Medicinal Plants Project

What visitors see:

1. **Welcome map.** A box with the project statement opens first ("About the project" reopens it). The map shows one dot per cedar sanctuary, each labeled. Click a dot to enter it.
2. **A sanctuary.** Either a looping forest video with forest sounds (Sadie Creek) or an embedded 360 view (Striped Peak). A **Learn More** button fades in at the bottom after a few seconds.
3. **Learn More** opens three options. Each option opens a large window with one video at a time (arrows and dots at the bottom). The forest video behind it pauses and the forest sounds drop to a whisper while it is open. **Back** returns to the three options.

## Edit everything in content.json (no code)

`settings`
- `welcomeTitle`, `welcomeText` - the page title and the line under it
- `introTitle`, `introText`, `introButton` - the pop-up box shown when the page first opens (set `introTitle` to "" to hide its heading)
- `learnMoreDelaySeconds` - seconds before the Learn More button appears
- `ambientAudio`, `ambientVolume`, `ambientDuckVolume` - forest sounds (used for video sanctuaries only)
- `startCenter`, `startZoom` - where the map opens

`sites` - one entry per sanctuary. The name in front (for example `"sadie-creek"`) is just an ID; keep it short, lowercase, no spaces.
- `displayName` - the label on the map and the heading on the page
- `latitude`, `longitude` - where the dot goes (move the dot by changing these)
- `labelPosition` - `"above"` or `"below"` the dot
- `type` - `"video"` (uses `panoramaVideo`) or `"viewer360"` (uses `embedUrl`)
- `learnMore` - the three options. Each has a `title` (the button text) and a list of `stories`.

A story has:
- `speaker` - big heading, for example "Talesha Francis, Lower Elwha Klallam"
- `title` - smaller line under it
- `video` - file such as "videos/talesha.mp4" (keep files under 25 MB for GitHub uploads), **or** `youtube` - a link or video ID
- `captions` - optional .vtt file for a `video`
- `description` - text under the video

Stories with no `video` or `youtube` show a "Video coming soon" box. To add a video later, fill in `video` (or `youtube`) and change the `speaker` and `title`. To add a second video to an option, copy the story line and add a comma between them; the arrows appear automatically.

## Optional: the timber sales map

An option can open the timber sales map instead of a video. Give that option `"type": "riskMap"` (and keep `"timberSalesMatch": "klallam"` on the site, the value from the layer's `Slug` column). It is switched off right now.

## Notes

- Locations of the two dots are approximate (Sadie Creek Campground, and the Striped Peak trailhead at Salt Creek Recreation Area).
- If the Striped Peak 360 view stays blank, the site hosting it may not allow embedding. The **Open 360 in new tab** button still works.
- Browsers only allow sound after a visitor has interacted with the page; the **Sound** button covers that.
- Background maps are Esri's classic public tile services. If they stop loading, change `basemapUrl` / `riskBasemapUrl` to the USGS tiles:
  - https://basemap.nationalmap.gov/arcgis/rest/services/USGSTopo/MapServer
  - https://basemap.nationalmap.gov/arcgis/rest/services/USGSImageryOnly/MapServer
