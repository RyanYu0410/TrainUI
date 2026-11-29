# The Subway Nexus — TrainUI

[English](README.md) · [简体中文](README.zh-CN.md)

A real-time transit information prototype focused on making New York City's G-line journey easier to understand through spatially legible route diagrams and live arrival data.

## Design rationale

Subway riders need to interpret a moving system under time pressure. Instead of exposing raw transit data, this project translates it into clear routes, station relationships, and arrival information. The work grew from an interaction-design exploration of the Classon Avenue G station.

## Implemented features

- G-line arrivals decoded from MTA GTFS-Realtime data.
- Multiple route-map layouts, including horizontal, vertical and MTA-inspired views.
- Horizontal map controls for light/dark, color/monochrome, folding and test-train visualization.
- Station information, train-detail interfaces and experimental route-planning endpoints.
- Browser-based presentation backed by Node.js and Express.

## System architecture

```mermaid
flowchart TD
    A["MTA GTFS-Realtime"] --> B["Node.js feed decoder"]
    B --> C["Express JSON API"]
    C --> D["Browser route and arrival interfaces"]
```

| Endpoint | Purpose |
| --- | --- |
| `/api/g-arrivals` | G-line arrival information |
| `/api/stations` | Station data |
| `/api/route-planning` | Experimental route planning |
| `/api/health` | Service health |

## Run locally

Requires Node.js 18+.

```sh
npm ci
npm start
```

If needed, configure `MTA_API_KEY` in a local `.env` file. Never commit credentials. Open http://localhost:3000 or the horizontal route-map prototype at `/route-roadmap-horizontal.html`.

The original arrival interface refreshes every 30 seconds and supports stop IDs such as `G24N` and `G24S`.

## Design demo

[Horizontal route-map prototype](https://trainui.onrender.com/route-roadmap-horizontal.html)

The deployed URL is historical and its present availability has not been verified. Runtime screenshots are pending capture.

## Scope and limitations

This is an experimental interaction-design prototype, not an official MTA product. Live information depends on feed availability and network connectivity; experimental routing should not replace official passenger guidance.
