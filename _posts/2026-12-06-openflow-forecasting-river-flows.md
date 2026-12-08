---
layout: post
title: "River Forecasting 101: The Idea Behind OpenFlow"
description: "How a river spike builds from mountain snow to your put-in, why five browser tabs fall short, and how OpenFlow tries to forecast it honestly."
tags: [whitewater, openflow, forecasting]
---

Picture Tuesday night in late May. You want to run the Royal Gorge this Saturday. Today's gauge looks great, except mountain snowpack is still heavy and warm days are lined up all week. Will Saturday be a fun bump, or is a snowmelt spike about to blow the river out?

Every whitewater paddler knows what happens next. You open five or six browser tabs -- USGS gauges, state water agencies, snowpack maps, upstream reservoirs, two weather apps, maybe a local forum -- and try to do hydrology in your head.

Flow makes or breaks a trip. Too low and you're dragging a raft over rocks; too high and a fun run becomes a safety call, a core part of the pre-trip [river beta and risk picture]({% post_url 2026-04-11-threat-models-and-risk-on-the-river %}) I've written about before.

I originally started [OpenFlow](https://github.com/tmart234/OpenFlow) to monitor snowmelt spikes in the Royal Gorge on the Arkansas River. What began as a tiny phone screen to stop tab-hopping forced me to learn how water actually moves from the mountains to a put-in -- and why predicting it is harder than it looks.

## Wait: Don't We Already Have Government River Forecasts?

Public agencies already run thousands of stream gauges, snow sensors, reservoir logs, and weather models, and National Weather Service (NWS) River Forecast Centers do an essential job protecting towns from floods. The catch is that **flood warning** and **everyday trip planning** are two different jobs.

Many popular whitewater stretches don't get routine, year-round official forecasts. Official NOAA gauge pages for the Arkansas near Parkdale (above the Royal Gorge) and the Rio Grande below Taos state it directly: forecasts are issued as needed during high water, and aren't routinely available. During big June 2024 snowmelt on the Arkansas, the regional NWS office even put out special daily forecasts for three weeks just for the rafting community -- which is great, and also proves the point. Outside flood windows, you're mostly on your own.

Meanwhile, the public clues live across separate agencies:

| Public Source | What It Gives You | What's Missing for Trip Planning |
|---|---|---|
| **USGS & State Water Offices** (e.g., Colorado DWR) | Real-time and past stream flow | Tells you right now, not Saturday |
| **USDA NRCS (SNOTEL)** | Mountain snowpack water content | Doesn't translate snow into cfs |
| **Bureau of Reclamation** | Reservoir storage and past releases | Missing future release schedules |
| **NOAA & NWS** | Weather and flood-stage forecasts | Not routine everywhere; main API doesn't archive past forecasts |

So in spring 2023, my very first version (`WW-app`, then `OpenFlowColorado`) tried the simplest fix possible: a bare-bones iPhone screen for two Colorado runs -- the Upper Colorado and the Arkansas -- putting current flow, snowpack percentage, reservoir fill, and local temps in one offline-friendly view.

<figure style="text-align: center; margin: 1.5rem auto;">
  <img src="{{ site.baseurl }}/public/openflow-2023-prototype.png" alt="Original spring 2023 OpenFlowColorado iPhone prototype showing Upper Colorado reservoir percentages, current flow, nearest snowpack SWE, and high/low temperatures" style="max-width: 260px; width: 100%; border: 2px solid #2b2b2b; border-radius: 12px; box-shadow: 0 4px 12px rgba(0,0,0,0.12); display: inline-block;">
  <figcaption style="font-size: 0.85em; color: #555; margin-top: 0.5rem;"><em>The spring 2023 prototype: reservoirs, current flow, nearest snowpack, and local temps on one screen -- useful for right now, silent about Saturday.</em></figcaption>
</figure>

That lasted three days. A dashboard still only shows what the river is doing *right now* and leaves *you* guessing about Saturday. Three days in, I hacked together a script pulling a year of flow and temperature to ask the real question: *can we predict where the river is headed?*

## How a River Spike Actually Happens (Mountaintop to Put-In)

Before touching software or AI, trace the water itself. Geologists and hydrologists already know this in their bones; if you're a paddler who mostly watches cfs numbers, seeing the physical chain makes every forecasting choice below click.

A Saturday spike in the Royal Gorge is the end of four steps:

1. **Fuel sits in the mountains (snowpack by elevation).** Low-elevation snow melts in April; high-alpine snow fuels runoff into June. Knowing how much snow remains -- and at which elevations -- tells you how much fuel is still in the tank.
2. **Weather turns the faucet (temperature, sun, and rain).** Warm, sunny stretches melt snow steadily, and warm overnight lows keep it melting through the night instead of refreezing. With rain, location and intensity matter: a heavy storm high in the basin hits way harder than light drizzle near the take-out.
3. **The ground acts like a sponge (soil moisture and ditches).** Dry soil absorbs early melt or a half-inch of rain before much reaches the creek. Once weeks of runoff saturate the ground, the sponge is full, and the next warm spell or storm flushes straight into the channel. Drought and summer irrigation ditches pull the other way, swallowing small rises before they reach you.
4. **Water already in the channel rolls downhill (travel time).** Once water enters the river upstream -- say at Wellsville above Royal Gorge, or Cerro above the Lower Taos Box -- gravity takes over. And here's a real quirk of river physics: **bigger pulses travel faster than low water.** On the Rio Grande between Cerro and Taos Junction Bridge, a modest rise usually takes around 11 hours to travel down the gorge; above 2,000 cfs, that same trip drops to roughly 4 hours.

{% include river_spike_chain.html %}

That splits *"what will this river do?"* into **two different jobs**: tracking water already moving downstream over the next 12 to 36 hours, and estimating how weather, snowpack, and soil wetness will create new runoff over days 2 to 14.

## How OpenFlow Solves Both Halves

Early versions of OpenFlow tried forcing one simple model fed local flow and temperature to do everything. That broke down fast: a model predicting daily flow from weather smooths out sharp hourly spikes -- it can tell you Thursday is climbing, not whether the crest hits the put-in at 8 a.m. or 8 p.m. Meanwhile, upstream gauges nail the next day or two, then go blind once that water passes downstream.

So OpenFlow splits the job the same way the river does, then blends both answers together:

{% include openflow_two_halves.html %}

### 1. Short-range upstream tracking (Hours 0 to 36)
No AI required. OpenFlow watches gauges and tributaries upstream of your run, adjusts travel time for current flow speed (faster when high, slower when low), adds local rain falling between gauges, and projects when the wave should arrive and roughly how big it will be.

### 2. Pattern-learning for the two-week outlook (Days 2 to 14)
Past tomorrow, upstream gauges run out of road. Rather than hand-coding fragile rules for every mix of dry soil, 80-degree days, and alpine snowpack, OpenFlow uses machine learning in its plainest form: it studies **25 years of real past seasons** across Mountain West rivers so the computer learns how each watershed actually responds. Today, it reads recent basin conditions plus 14-day weather forecasts to estimate where flow is headed.

### 3. Blending both -- and showing a range, not one fake-exact number
Right now, you trust water you can measure upstream; four days out, you lean on the watershed forecast. OpenFlow blends smoothly from one to the other.

Just as important is showing an **honest range** instead of one crisp number. A screen saying **"Saturday: 1,400 cfs"** hides the difference between *"almost certainly near 1,400"* and *"anywhere from 1,000 to 2,100 if Thursday's storm hits."* OpenFlow wraps the likely curve in a low-to-high band that stays tight over the next day, widens as weather gets fuzzier, and widens automatically whenever upstream tracking and the 14-day model disagree.

## Wait: Where Does This Break?

Any honest tool should tell you where it goes blind. Testing OpenFlow surfaced three real limits.

**The dam problem: sensors can't read a water manager's mind.** Western rivers are heavily managed, so I assumed adding historical reservoir storage and release logs had to help. When we tested it across major Western dams, forecasts got slightly *worse*. Yesterday's dam release already shows up at the gauge downstream, so the model sees water that left the dam. What changes *tomorrow's* river is a water manager's planned release schedule for next week -- a human decision missing from historical sensor logs.

**Sudden summer storms.** Localized monsoon cloudbursts over one canyon are hard for any weather model to place days ahead, and daily trends can under-call flash spikes. When a fast storm is firing and NWS has an active gauge forecast, trust the storm forecast.

**Proving it beats doing nothing.** Before trusting any forecast, ask one sanity check: **does it beat guessing "tomorrow will look like today"?** Rivers have momentum, so on calm weeks "no change" is surprisingly hard to beat -- and testing a model on *actual past weather* (perfect hindsight) hides how badly messy weather forecasts hurt accuracy. OpenFlow blocks any weekly model update that fails to beat "no change" or misses rising peaks, checks itself on real archived weather forecasts, and logs a daily public scoreboard beside official NWS forecasts once the river actually shows up.

| River Scenario | What Happens | What to Trust |
|---|---|---|
| **Pulse already upstream (0–36h)** | Water is in the channel; speed scales with flow | Short-range upstream tracking |
| **Multi-day snowmelt (Days 2–14)** | Temps, snowpack, and soil drive a gradual shift | Blended forecast + watch range width |
| **Managed dam release change** | Past sensors can't see next week's human schedule | Official dam release notices |
| **Pop-up summer thunderstorm** | Fast local runoff outruns daily weather trends | Active NWS storm forecast & eyes on the sky |

## Where the Idea Is Headed

From that two-river Royal Gorge screen in 2023 -- with a brief 2024 detour running a Raspberry Pi home server just to pull agency data -- OpenFlow has settled into a simpler open setup. Automated jobs gather the public datasets, retrain compact models weekly, and publish tiny daily updates built to run right on a phone with no paid backend server, staying useful even when cell service drops in a canyon.

Today it covers a core group of Mountain West rivers (Royal Gorge, Lower Taos Box, Westwater, Clear Creek, the Dolores, the Conejos, and the Gunnison). The bigger goal is teaching one shared model what makes watersheds physically alike -- drainage size, elevation, soil, bedrock depth, forest cover -- so it can scale across dozens of Western rivers and eventually give paddlers a real heads-up even on smaller creeks that never get official forecasts.

## How to Read Any River Forecast From Now On

No forecast replaces reading the water at the put-in or walking around a rapid that runs bigger than expected. Whether you ever use OpenFlow or stick to your favorite gauge site, three questions tell you how much to trust any forecast:

1. **Where is the call coming from?** Water already measured upstream (best for today and tomorrow), or future weather and snowpack (needed for next week)?
2. **How wide is the uncertainty?** One clean number hides risk; a range tells you whether to plan for a normal run or a sudden bump.
3. **What sits outside the model's view?** A managed dam upstream or a pop-up summer thunderstorm can rewrite any forecast overnight.

That's the idea behind OpenFlow: turning scattered public water data into honest, open beta so you spend less time guessing across six tabs and more time making good calls on the water. To peek under the hood, check out the [OpenFlow Wiki](https://github.com/tmart234/OpenFlow/wiki) or the [repo on GitHub](https://github.com/tmart234/OpenFlow).

SYOTR 🫳
