# /map-3d

> Apple-Maps-style 3D city navigation for HyperFrames (three.js) built from REAL OpenStreetMap streets of any city (Tehran by default) - white extruded buildings with window rows and a warm ground-floor band, wide light roads with lane dashes, round street trees, moving cars, soft shadows, a blue route that shows only ahead of a blue location dot with a heading arrow, a camera that flies with the dot, destination pin with label, black turn banner, place card, optional red error circle. Use for /map-3d, /map-route style shots, navigation, GPS, "route to a cafe", city maps in a film.

Complete text of this skill: its SKILL.md, 1 more guide(s) and 2 code file(s). To install it with images and libraries: [map-3d.zip](https://mikaeelroghanian-spec.github.io/Prompt-generator/skills/map-3d.zip), unzip into the skills folder.

## SKILL.md

# /map-3d

A tested HyperFrames composition. Do not rebuild the city: copy the template and edit only its JSON config. Example render: `examples/tehran-route.mp4`.

## Use

1. Copy everything in `template/` (`index.html`, `city.json`, `lib/three.module.min.js`) into the HyperFrames project (root or a sub-composition folder). Set the root `data-duration` to the config `"duration"`.
2. Default `city.json` is central Tehran (Valiasr / Enghelab area) with a 1.6 km route to a cafe. For another place or route, regenerate it (data © OpenStreetMap, keep the small credit in the corner):
   ```
   python scripts/fetch_city.py --lat <centre> --lon <centre> --radius 600 --start <lat,lon> --end <lat,lon> --out template/city.json
   ```
   It caches the raw download (`osm-*.json`), finds the route along real streets, widens roads for a nav-map look, plants street trees and fills empty frontage with buildings where OSM has none.
3. Render with `-w 1` or `-w 2` on this machine (a 10 s draft takes about 25 s).

## Config (times in seconds; route progress p: 0 = start, 1 = end)

| Key | Meaning |
|---|---|
| `route.drawStart` / `drawDur` | the blue line draws ahead to the destination |
| `route.puckStart` / `puckDur` / `puckFrom` / `puckTo` | the location dot travels the route (the line behind it disappears) |
| `cameraKeys` | list of `{t, p, dist, pitch, yaw, yawOffset}` or `{t, center:[x,z], ...}`; `"p": "puck"` locks the camera on the moving dot; `"yaw": "route"` looks along the route (smoothed at corners). dist 250-320 / pitch 52-58 = close follow like the reference; 550-900 / 62-72 = overview |
| `cars` | number of moving cars (220 default; part of them drive the route street) |
| `errorCircle` | `{start, dur, rFrom, rTo, center?}` red translucent circle growing around the dot (or a point), metres; null to hide |
| `pin` | `{label, start}` destination pin and its label |
| `banner` | `{start, end, distance, street, arrow: right/left/straight}` black turn banner, Persian text, or null |
| `card` | `{start, end?, title, subtitle, button}` white place card at the bottom, or null |
| `colors` | ground, sky, road, roadEdge, park, water, building, tree, treeDark, route, routeEdge, puck, pin, error |
| `facades` | optional list of facade colours (default: warm Tehran palette of cream, sand, beige and pale grey; one per building) |

Buildings get dark framed windows with a sky reflection, a balcony slab per floor, a darker storefront band at street level and rooftop water tanks and AC units, so they read as houses, not boxes.

## Look (matched to the Apple Maps reference reel)

Light grey ground, near-white wide roads with grey edges and lane dashes, white buildings with window grids and a beige storefront band, slightly brighter roofs, round two-tone green trees along streets, small cars with dark cabins, soft sun shadows, light haze only near the horizon at any zoom. The route is a thick blue line with a white edge, only ahead of the dot.

## Combine

- Into or out of the globe (`/globe-arcs`): pull the camera to an overview (`dist` 900, `pitch` 72) and cross with `zoom-through-transition` + `motion-blur`.
- Persian text overlays and the phone UI (`/smooth-ui-promo`) go in HyperFrames above this composition.


---

## File: NOT-INCLUDED.md

# Files left out of the public copy

The skill's method and code are complete. Put your own file with the same name in the same place before you render an example that uses it.

- `map-3d/examples/error-circle.mp4`: video (presenter footage, clips of others, or a large preview)
- `map-3d/examples/tehran-route.mp4`: video (presenter footage, clips of others, or a large preview)


---

## File: scripts/fetch_city.py

```python
"""Fetch a real city block from OpenStreetMap and prepare it for the map-3d template.

    python fetch_city.py --lat 35.7006 --lon 51.4040 --radius 700 \
        --start 35.6975,51.3985 --end 35.7040,51.4095 --out ../template/city.json

Downloads buildings, roads, parks/green, water and trees inside a square (Overpass API, data (c) OpenStreetMap
contributors, ODbL: show "© OpenStreetMap" somewhere in the film), converts them to local metres
(x = east, z = south, origin at the centre), computes a walking/driving route along the real road network from
--start to --end (Dijkstra) and places street trees. Output is one JSON file read by template/index.html.
"""
import argparse
import heapq
import json
import math
import random
import urllib.parse
import urllib.request
from pathlib import Path

HERE = Path(__file__).resolve().parent
# widths in metres, generous like a stylised 3D nav map (wide boulevards read better on a phone)
ROAD_W = {'motorway': 32, 'trunk': 30, 'primary': 28, 'secondary': 24, 'tertiary': 19, 'unclassified': 13,
          'residential': 13, 'living_street': 9, 'service': 6, 'pedestrian': 9, 'footway': 3, 'path': 2.5,
          'cycleway': 3, 'steps': 3, 'motorway_link': 14, 'trunk_link': 14, 'primary_link': 14,
          'secondary_link': 12, 'tertiary_link': 11}
TREE_ROADS = {'primary', 'secondary', 'tertiary', 'residential', 'trunk', 'pedestrian', 'unclassified'}


def overpass(lat, lon, r):
    dlat = r / 110540.0
    dlon = r / (111320.0 * math.cos(math.radians(lat)))
    bb = f'{lat - dlat},{lon - dlon},{lat + dlat},{lon + dlon}'
    q = f"""[out:json][timeout:90];
(
  way["building"]({bb});
  way["highway"]({bb});
  way["leisure"~"park|garden|pitch|playground"]({bb});
  way["landuse"~"grass|forest|recreation_ground|cemetery|meadow|village_green"]({bb});
  way["natural"~"water|wood|scrub"]({bb});
  way["waterway"~"river|canal|stream"]({bb});
  node["natural"="tree"]({bb});
);
out body geom qt;"""
    data = urllib.parse.urlencode({'data': q}).encode()
    for url in ('https://overpass-api.de/api/interpreter', 'https://overpass.private.coffee/api/interpreter',
                'https://maps.mail.ru/osm/tools/overpass/api/interpreter', 'https://overpass.kumi.systems/api/interpreter'):
        try:
            req = urllib.request.Request(url, data=data, headers={'User-Agent': 'map-3d-skill/1.0'})
            with urllib.request.urlopen(req, timeout=300) as r_:
                return json.loads(r_.read().decode('utf-8'))
        except Exception as e:  # try the mirror
            last = e
    raise SystemExit(f'Overpass failed: {last}')


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument('--lat', type=float, required=True)
    ap.add_argument('--lon', type=float, required=True)
    ap.add_argument('--radius', type=float, default=700, help='half size of the square in metres')
    ap.add_argument('--start', help='lat,lon of the route start')
    ap.add_argument('--end', help='lat,lon of the route end')
    ap.add_argument('--seed', type=int, default=7)
    ap.add_argument('--no-fill', dest='fill', action='store_false', help='do not add procedural buildings where OSM has none')
    ap.add_argument('--out', default=str(HERE.parent / 'template' / 'city.json'))
    a = ap.parse_args()
    rnd = random.Random(a.seed)
    lat0, lon0 = a.lat, a.lon
    kx, kz = 111320.0 * math.cos(math.radians(lat0)), 110540.0

    def xz(la, lo):
        return [round((lo - lon0) * kx, 1), round(-(la - lat0) * kz, 1)]

    cache = Path(a.out).with_name(f'osm-{lat0:.4f}-{lon0:.4f}-{int(a.radius)}.json')
    if cache.exists():
        osm = json.loads(cache.read_text(encoding='utf-8'))
    else:
        osm = overpass(lat0, lon0, a.radius)
        cache.write_text(json.dumps(osm), encoding='utf-8')
    nodes = {e['id']: (e['lat'], e['lon']) for e in osm['elements'] if e['type'] == 'node' and 'lat' in e}
    for e in osm['elements']:  # "out geom": node coordinates come inline with each way
        if e['type'] == 'way' and 'geometry' in e:
            for nid, g in zip(e.get('nodes', []), e['geometry']):
                if g:
                    nodes[nid] = (g['lat'], g['lon'])
    buildings, roads, greens, water, rivers, trees = [], [], [], [], [], []
    graph = {}
    lim = a.radius * 1.05
    for e in osm['elements']:
        if e['type'] == 'node' and e.get('tags', {}).get('natural') == 'tree':
            trees.append(xz(e['lat'], e['lon']))
        if e['type'] != 'way':
            continue
        t = e.get('tags', {})
        pts = [xz(*nodes[n]) for n in e['nodes'] if n in nodes]
        if len(pts) < 2:
            continue
        if 'building' in t:
            if len(pts) < 4:
                continue
            h = None
            try:
                h = float(str(t.get('height', '')).replace('m', '').strip())
            except ValueError:
                pass
            if not h:
                try:
                    h = float(t.get('building:levels')) * 3.3 + 1.0
                except (TypeError, ValueError):
                    h = rnd.choice([9, 10.5, 12, 13.5, 15, 16.5, 18, 21, 24]) + rnd.random() * 2
            buildings.append({'p': pts[:-1] if pts[0] == pts[-1] else pts, 'h': round(min(h, 120), 1)})
        elif 'highway' in t and t['highway'] in ROAD_W:
            kind = t['highway']
            roads.append({'p': pts, 'w': ROAD_W[kind], 'k': kind})
            ids = [n for n in e['nodes'] if n in nodes]
            for u, v in zip(ids, ids[1:]):
                pu, pv = xz(*nodes[u]), xz(*nodes[v])
                d = math.dist(pu, pv)
                graph.setdefault(u, []).append((v, d))
                graph.setdefault(v, []).append((u, d))
            if kind in TREE_ROADS:  # street trees on both sides, every ~13 m
                off = ROAD_W[kind] / 2 + 2.2
                for (x1, z1), (x2, z2) in zip(pts, pts[1:]):
                    L = math.dist((x1, z1), (x2, z2))
                    if L < 1:
                        continue
                    nx, nz = -(z2 - z1) / L, (x2 - x1) / L
                    k = 6.0
                    while k < L - 4:
                        for s in (-1, 1):
                            if rnd.random() < 0.85:
                                trees.append([round(x1 + (x2 - x1) * k / L + nx * off * s, 1), round(z1 + (z2 - z1) * k / L + nz * off * s, 1)])
                        k += 11 + rnd.random() * 5
        elif t.get('waterway') in ('river', 'canal', 'stream'):
            rivers.append({'p': pts, 'w': 14 if t['waterway'] != 'stream' else 5})
        elif t.get('natural') == 'water':
            water.append(pts)
        else:
            greens.append(pts)
            # fill parks with trees
            xs, zs = [p[0] for p in pts], [p[1] for p in pts]
            area = (max(xs) - min(xs)) * (max(zs) - min(zs))
            for _ in range(int(min(area / 160, 400))):
                q = [rnd.uniform(min(xs), max(xs)), rnd.uniform(min(zs), max(zs))]
                if inside(q, pts):
                    trees.append([round(q[0], 1), round(q[1], 1)])

    if a.fill:
        added = fill_frontage(buildings, roads, greens, water, rnd, lim)
        print(f'filled {added} procedural buildings along real streets (OSM had {len(buildings) - added})')

    # drop trees that fall inside buildings (coarse grid test)
    grid = {}
    for i, b in enumerate(buildings):
        xs, zs = [p[0] for p in b['p']], [p[1] for p in b['p']]
        for gx in range(int(min(xs) // 20), int(max(xs) // 20) + 1):
            for gz in range(int(min(zs) // 20), int(max(zs) // 20) + 1):
                grid.setdefault((gx, gz), []).append(i)
    trees = [p for p in trees if abs(p[0]) < lim and abs(p[1]) < lim and not any(inside(p, buildings[i]['p']) for i in grid.get((int(p[0] // 20), int(p[1] // 20)), []))]

    route = []
    if a.start and a.end:
        s = tuple(map(float, a.start.split(','))); g = tuple(map(float, a.end.split(',')))
        near = lambda ll: min(graph, key=lambda n: (nodes[n][0] - ll[0]) ** 2 + ((nodes[n][1] - ll[1]) * math.cos(math.radians(lat0))) ** 2)
        src, dst = near(s), near(g)
        dist, prev, pq = {src: 0}, {}, [(0, src)]
        while pq:
            d, u = heapq.heappop(pq)
            if u == dst:
                break
            if d > dist.get(u, 1e18):
                continue
            for v, w in graph.get(u, []):
                if d + w < dist.get(v, 1e18):
                    dist[v] = d + w; prev[v] = u; heapq.heappush(pq, (d + w, v))
        if dst in dist:
            n, path = dst, [dst]
            while n != src:
                n = prev[n]; path.append(n)
            route = [xz(*nodes[n]) for n in reversed(path)]
        else:
            print('warning: no route found between start and end')
    out = {'center': [lat0, lon0], 'radius': a.radius, 'buildings': buildings, 'roads': roads, 'greens': greens,
           'water': water, 'rivers': rivers, 'trees': trees[:9000], 'route': route,
           'attribution': '© OpenStreetMap contributors'}
    Path(a.out).write_text(json.dumps(out, separators=(',', ':'), ensure_ascii=True), encoding='ascii')
    rl = sum(math.dist(p, q) for p, q in zip(route, route[1:]))
    print(f'{len(buildings)} buildings, {len(roads)} roads, {len(greens)} green areas, {len(trees)} trees, route {len(route)} points / {rl:.0f} m -> {a.out}')


def fill_frontage(buildings, roads, greens, water, rnd, lim, cell=3.0):
    """Place rectangular buildings along both sides of real streets wherever the land is free."""
    occ = set()

    def mark_poly(poly, pad=0.0):
        xs, zs = [p[0] for p in poly], [p[1] for p in poly]
        for gx in range(int((min(xs) - pad) // cell), int((max(xs) + pad) // cell) + 1):
            for gz in range(int((min(zs) - pad) // cell), int((max(zs) + pad) // cell) + 1):
                if inside(((gx + .5) * cell, (gz + .5) * cell), poly):
                    occ.add((gx, gz))

    def mark_line(pts, half):
        for (x1, z1), (x2, z2) in zip(pts, pts[1:]):
            L = max(math.dist((x1, z1), (x2, z2)), 1e-6)
            n = int(L / (cell * .5)) + 1
            for i in range(n + 1):
                cx, cz = x1 + (x2 - x1) * i / n, z1 + (z2 - z1) * i / n
                r = int(half // cell) + 1
                for dx in range(-r, r + 1):
                    for dz in range(-r, r + 1):
                        gx, gz = int(cx // cell) + dx, int(cz // cell) + dz
                        if math.dist(((gx + .5) * cell, (gz + .5) * cell), (cx, cz)) <= half:
                            occ.add((gx, gz))

    for b in buildings:
        mark_poly(b['p'], 1.0)
    for g in greens + water:
        mark_poly(g)
    for r in roads:
        mark_line(r['p'], r['w'] / 2 + 1.5)

    def free(rect):
        xs, zs = [p[0] for p in rect], [p[1] for p in rect]
        cells = []
        for gx in range(int(min(xs) // cell), int(max(xs) // cell) + 1):
            for gz in range(int(min(zs) // cell), int(max(zs) // cell) + 1):
                if inside(((gx + .5) * cell, (gz + .5) * cell), rect):
                    if (gx, gz) in occ:
                        return None
                    cells.append((gx, gz))
        return cells

    added = 0
    for r in roads:
        if r['k'] in ('footway', 'path', 'steps', 'cycleway', 'motorway', 'motorway_link'):
            continue
        for (x1, z1), (x2, z2) in zip(r['p'], r['p'][1:]):
            L = math.dist((x1, z1), (x2, z2))
            if L < 10:
                continue
            ux, uz = (x2 - x1) / L, (z2 - z1) / L
            nx, nz = -uz, ux
            for side in (-1, 1):
                k = 2.0
                while k < L - 6:
                    w = rnd.uniform(10, 20); d = rnd.uniform(12, 24)
                    s0 = r['w'] / 2 + 2.5
                    cx, cz = x1 + ux * (k + w / 2), z1 + uz * (k + w / 2)
                    ox, oz = nx * side, nz * side
                    q = [(cx - ux * w / 2 + ox * s0, cz - uz * w / 2 + oz * s0), (cx + ux * w / 2 + ox * s0, cz + uz * w / 2 + oz * s0),
                         (cx + ux * w / 2 + ox * (s0 + d), cz + uz * w / 2 + oz * (s0 + d)), (cx - ux * w / 2 + ox * (s0 + d), cz - uz * w / 2 + oz * (s0 + d))]
                    if all(abs(p[0]) < lim and abs(p[1]) < lim for p in q):
                        cells = free(q)
                        if cells:
                            for c in cells:
                                occ.add(c)
                            h = rnd.choice([10, 12, 13.5, 15, 16.5, 18, 19.5, 22, 25]) + rnd.random() * 1.5
                            buildings.append({'p': [[round(p[0], 1), round(p[1], 1)] for p in q], 'h': round(h, 1)})
                            added += 1
                    k += w + rnd.uniform(0.6, 2.5)
    return added


def inside(p, poly):
    x, z, c = p[0], p[1], False
    j = len(poly) - 1
    for i in range(len(poly)):
        xi, zi = poly[i]; xj, zj = poly[j]
        if (zi > z) != (zj > z) and x < (xj - xi) * (z - zi) / ((zj - zi) or 1e-9) + xi:
            c = not c
        j = i
    return c


if __name__ == '__main__':
    main()
```


---

## File: template/index.html

```html
<!doctype html>
<html lang="fa" data-resolution="portrait">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=1080, height=1920" />
<script src="https://cdn.jsdelivr.net/npm/gsap@3.15.0/dist/gsap.min.js"></script>
<style>
  :root { --font: "Vazirmatn", "Inter", sans-serif; }
  * { margin: 0; padding: 0; box-sizing: border-box; }
  html, body { width: 1080px; height: 1920px; overflow: hidden; background: #e9ecf0; }
  #root { position: relative; width: 1080px; height: 1920px; font-family: var(--font); }
  #map { position: absolute; inset: 0; width: 1080px; height: 1920px; }
  #banner { position: absolute; left: 48px; right: 48px; top: 96px; height: 170px; border-radius: 34px; background: rgba(22,24,28,.94);
    color: #fff; display: flex; align-items: center; gap: 30px; padding: 0 44px; direction: rtl; opacity: 0;
    box-shadow: 0 18px 40px rgba(0,0,0,.25); }
  #banner .arw { width: 86px; height: 86px; flex: none; }
  #banner .dst { font: 800 64px/1 var(--font); }
  #banner .st { font: 500 32px/1.2 var(--font); color: #c9ced6; margin-top: 10px; }
  #card { position: absolute; left: 40px; right: 40px; bottom: 120px; border-radius: 40px; background: #fff; padding: 44px 48px; direction: rtl;
    box-shadow: 0 24px 60px rgba(30,40,60,.22); opacity: 0; }
  #card .t { font: 800 54px/1.1 var(--font); color: #111; }
  #card .s { font: 500 32px/1.4 var(--font); color: #6b7280; margin-top: 10px; }
  #card .b { margin-top: 30px; display: inline-block; background: #1f7cf5; color: #fff; font: 700 34px/1 var(--font); padding: 22px 40px; border-radius: 999px; }
  #pinLabel { position: absolute; transform: translate(-50%, -100%); font: 700 30px/1 var(--font); color: #222; background: #fff; padding: 12px 22px;
    border-radius: 999px; box-shadow: 0 8px 20px rgba(0,0,0,.18); white-space: nowrap; opacity: 0; }
  #attrib { position: absolute; left: 24px; bottom: 18px; font: 500 18px/1 "Inter", sans-serif; color: rgba(60,64,72,.55); }
</style>
</head>
<body>
<div id="root" data-composition-id="main" data-start="0" data-duration="10" data-width="1080" data-height="1920">
  <canvas id="map" width="1080" height="1920"></canvas>
  <div id="pinLabel"></div>
  <div id="banner"><svg class="arw" viewBox="0 0 24 24"><path id="arwPath" fill="#fff" d=""/></svg>
    <div><div class="dst"></div><div class="st"></div></div></div>
  <div id="card"><div class="t"></div><div class="s"></div><div class="b"></div></div>
  <div id="attrib">© OpenStreetMap</div>
</div>

<!-- Everything the scene shows is set here. Times in seconds; route progress p goes 0 (start) to 1 (end). -->
<script type="application/json" id="map-config">
{
  "duration": 10,
  "data": "./city.json",
  "colors": { "ground": "#dfe2e7", "sky": "#eef1f5", "road": "#fbfcfd", "roadEdge": "#d6dae0", "park": "#c4e3b0",
              "water": "#9dcff5", "building": "#ffffff", "tree": "#86c96a", "treeDark": "#5ea94a",
              "route": "#1f7cf5", "routeEdge": "#ffffff", "puck": "#1f7cf5", "pin": "#ff6a1a", "error": "#ff3b30" },
  "route": { "drawStart": 0.3, "drawDur": 2.0, "puckStart": 1.2, "puckDur": 8.0, "puckFrom": 0.0, "puckTo": 1.0, "width": 7 },
  "cameraKeys": [
    { "t": 0,   "p": "puck", "dist": 420, "pitch": 64, "yaw": "route", "yawOffset": 0 },
    { "t": 3,   "p": "puck", "dist": 290, "pitch": 55, "yaw": "route", "yawOffset": 0 },
    { "t": 7.5, "p": "puck", "dist": 300, "pitch": 54, "yaw": "route", "yawOffset": 0 },
    { "t": 10,  "p": 1.0,    "dist": 560, "pitch": 70, "yaw": "route", "yawOffset": 25 }
  ],
  "cars": 220,
  "errorCircle": null,
  "pin": { "label": "کافه", "start": 1.0 },
  "banner": { "start": 0.6, "end": 7.5, "distance": "۲۰۰ متر", "street": "خیابان ولیعصر", "arrow": "right" },
  "card": { "start": 8.6, "title": "کافه نسبیت", "subtitle": "کافه – ۴ دقیقه پیاده", "button": "مسیر" }
}
</script>

<script>
  window.__hf = window.__hf || {}; window.__hf.buildReady = window.__hf.buildReady || {};
  window.__hf.buildReady["map3d"] = new Promise(r => { window.__mapReady = r; });
  window.addEventListener("hf-seek", e => {
    if (window.__mapRender) window.__mapRender(e.detail.time);
    else e.detail.waitUntil(window.__hf.buildReady["map3d"].then(() => window.__mapRender(e.detail.time)));
  });
  const tl = gsap.timeline({ paused: true });
  window.__timelines["main"] = tl; tl.seek(0);
</script>

<script type="module">
import * as THREE from "./lib/three.module.min.js";
const C = JSON.parse(document.getElementById("map-config").textContent);
const D = await (await fetch(C.data)).json();
const col = h => new THREE.Color(h), DEG = Math.PI / 180;
const clamp01 = x => Math.min(1, Math.max(0, x));
const ease = x => x < .5 ? 4 * x * x * x : 1 - Math.pow(-2 * x + 2, 3) / 2, eOut = x => 1 - Math.pow(1 - x, 3);
function mulberry32(a) { return () => { a |= 0; a = a + 0x6D2B79F5 | 0; let t = Math.imul(a ^ a >>> 15, 1 | a); t = t + Math.imul(t ^ t >>> 7, 61 | t) ^ t; return ((t ^ t >>> 14) >>> 0) / 4294967296; }; }
const rnd = mulberry32(11);

const canvas = document.getElementById("map");
const renderer = new THREE.WebGLRenderer({ canvas, antialias: true, preserveDrawingBuffer: true });
renderer.setPixelRatio(1); renderer.setSize(1080, 1920, false);
renderer.shadowMap.enabled = true; renderer.shadowMap.type = THREE.PCFSoftShadowMap;
renderer.outputColorSpace = THREE.SRGBColorSpace;
const scene = new THREE.Scene(); scene.background = col(C.colors.sky);
scene.fog = new THREE.Fog(col(C.colors.sky), 380, 1150);
const camera = new THREE.PerspectiveCamera(34, 1080 / 1920, 1, 4000);
scene.add(new THREE.HemisphereLight(0xffffff, 0xc3c9d2, 1.15));
const sun = new THREE.DirectionalLight(0xffffff, 1.55); sun.castShadow = true;
sun.shadow.mapSize.set(2048, 2048); sun.shadow.bias = -0.0004; sun.shadow.normalBias = 0.6;
const sc = sun.shadow.camera; sc.left = -300; sc.right = 300; sc.top = 300; sc.bottom = -300; sc.near = 10; sc.far = 1400;
scene.add(sun, sun.target);

// ground
const R = D.radius * 1.6;
const ground = new THREE.Mesh(new THREE.PlaneGeometry(R * 4, R * 4), new THREE.MeshLambertMaterial({ color: col(C.colors.ground) }));
ground.rotation.x = -Math.PI / 2; ground.receiveShadow = true; scene.add(ground);

// flat polygons (parks, water)
function flat(polys, color, y) {
  const geos = [];
  for (const p of polys) { if (p.length < 3) continue; const s = new THREE.Shape(p.map(q => new THREE.Vector2(q[0], -q[1]))); const g = new THREE.ShapeGeometry(s); g.rotateX(-Math.PI / 2); g.translate(0, y, 0); geos.push(g.toNonIndexed()); }
  const m = new THREE.Mesh(merge(geos), new THREE.MeshLambertMaterial({ color: col(color), side: THREE.DoubleSide })); m.receiveShadow = true; scene.add(m);
}
function merge(geos, withColor = false) {
  let n = 0; for (const g of geos) n += g.attributes.position.count;
  const pos = new Float32Array(n * 3), nor = new Float32Array(n * 3), cl = withColor ? new Float32Array(n * 3) : null; let o = 0;
  for (const g of geos) { if (!g.attributes.normal) g.computeVertexNormals(); pos.set(g.attributes.position.array, o * 3); nor.set(g.attributes.normal.array, o * 3); if (cl) cl.set(g.attributes.color.array, o * 3); o += g.attributes.position.count; }
  const m = new THREE.BufferGeometry(); m.setAttribute("position", new THREE.BufferAttribute(pos, 3)); m.setAttribute("normal", new THREE.BufferAttribute(nor, 3)); if (cl) m.setAttribute("color", new THREE.BufferAttribute(cl, 3)); return m;
}
flat(D.greens, C.colors.park, 0.06);
flat(D.water, C.colors.water, 0.08);

// roads: edge ribbon under a lighter fill ribbon, round joints
function ribbon(pts, w, y) {
  const P = [], N = [];
  for (let i = 0; i < pts.length - 1; i++) {
    const [x1, z1] = pts[i], [x2, z2] = pts[i + 1], L = Math.hypot(x2 - x1, z2 - z1); if (L < .01) continue;
    const nx = -(z2 - z1) / L * w / 2, nz = (x2 - x1) / L * w / 2;
    // counter-clockwise seen from above, so the lit face points up
    P.push(x1 + nx, y, z1 + nz, x2 + nx, y, z2 + nz, x1 - nx, y, z1 - nz, x2 + nx, y, z2 + nz, x2 - nx, y, z2 - nz, x1 - nx, y, z1 - nz);
    for (let k = 0; k < 6; k++) N.push(0, 1, 0);
  }
  for (const [x, z] of pts) { const seg = 12; for (let k = 0; k < seg; k++) { const a0 = k / seg * Math.PI * 2, a1 = (k + 1) / seg * Math.PI * 2;
    P.push(x, y, z, x + Math.cos(a1) * w / 2, y, z + Math.sin(a1) * w / 2, x + Math.cos(a0) * w / 2, y, z + Math.sin(a0) * w / 2); N.push(0, 1, 0, 0, 1, 0, 0, 1, 0); } }
  const g = new THREE.BufferGeometry(); g.setAttribute("position", new THREE.Float32BufferAttribute(P, 3)); g.setAttribute("normal", new THREE.Float32BufferAttribute(N, 3)); return g;
}
const roadEdge = [], roadFill = [];
for (const r of D.roads) { roadEdge.push(ribbon(r.p, r.w + 1.6, 0.10)); roadFill.push(ribbon(r.p, r.w, 0.14)); }
for (const r of D.rivers) roadFill.push(ribbon(r.p, r.w, 0.09));
const mkFlat = (geos, color) => { const m = new THREE.Mesh(merge(geos), new THREE.MeshLambertMaterial({ color: col(color), side: THREE.DoubleSide })); m.receiveShadow = true; scene.add(m); };
mkFlat(roadEdge, C.colors.roadEdge); mkFlat(roadFill, C.colors.road);
// dashed lane markings on wide roads
const dashes = [];
for (const r of D.roads) { if (r.w < 18) continue;
  const cum = [0]; for (let i = 1; i < r.p.length; i++) cum.push(cum[i - 1] + Math.hypot(r.p[i][0] - r.p[i - 1][0], r.p[i][1] - r.p[i - 1][1]));
  for (let s = 4; s < cum[cum.length - 1] - 6; s += 12) { const a = along(r.p, cum, s), b = along(r.p, cum, s + 5); dashes.push(ribbon([[a.x, a.z], [b.x, b.z]], 0.55, 0.17)); } }
if (dashes.length) { const m = new THREE.Mesh(merge(dashes), new THREE.MeshBasicMaterial({ color: col("#c9cfd8"), side: THREE.DoubleSide })); scene.add(m); }

// buildings: extruded footprints, soft vertical shading (fake ambient occlusion at the base)
const m4Roof = new THREE.Matrix4(), qRoof = new THREE.Quaternion();
// warm Tehran-like facade palette; one colour per building, plus rooftop clutter (water tanks, AC units)
const FACADES = (C.facades || ["#f4efe6", "#eee3d2", "#e8d9c4", "#f1ebe3", "#e6d2bf", "#dfe3e6", "#efe1cf", "#f6f3ee", "#e2cdb8", "#ebe6df"]).map(col);
const bGeos = [], roofBits = [];
for (const b of D.buildings) {
  const s = new THREE.Shape(b.p.map(q => new THREE.Vector2(q[0], -q[1])));
  const g = new THREE.ExtrudeGeometry(s, { depth: b.h, bevelEnabled: false }); g.rotateX(-Math.PI / 2);
  const base = FACADES[Math.floor(rnd() * FACADES.length)];
  const ng = g.toNonIndexed(), pa = ng.attributes.position, c = new Float32Array(pa.count * 3);
  for (let i = 0; i < pa.count; i++) { const y = pa.getY(i), k = 0.82 + 0.18 * Math.min(1, y / 9); c[i * 3] = base.r * k; c[i * 3 + 1] = base.g * k; c[i * 3 + 2] = base.b * k; }
  ng.setAttribute("color", new THREE.BufferAttribute(c, 3)); ng.computeVertexNormals(); bGeos.push(ng);
  let cx = 0, cz = 0; for (const q of b.p) { cx += q[0]; cz += q[1]; } cx /= b.p.length; cz /= b.p.length;
  const nb = 1 + Math.floor(rnd() * 3);
  for (let k = 0; k < nb; k++) roofBits.push({ x: cx + (rnd() - .5) * 5, z: cz + (rnd() - .5) * 5, y: b.h, tank: rnd() < .45, r: rnd() });
}
// rooftop water tanks (cylinders) and AC boxes, instanced
const tankG = new THREE.CylinderGeometry(0.9, 0.9, 1.6, 14), acG = new THREE.BoxGeometry(1.4, 0.9, 1.0);
const tanks = roofBits.filter(o => o.tank), acs = roofBits.filter(o => !o.tank);
const tankM = new THREE.InstancedMesh(tankG, new THREE.MeshLambertMaterial({ color: col("#d9dde2") }), tanks.length);
const acM = new THREE.InstancedMesh(acG, new THREE.MeshLambertMaterial({ color: col("#c7ccd2") }), acs.length);
tanks.forEach((o, i) => { m4Roof.compose(new THREE.Vector3(o.x, o.y + 0.8, o.z), qRoof, new THREE.Vector3(1, 1, 1)); tankM.setMatrixAt(i, m4Roof); });
acs.forEach((o, i) => { qRoof.setFromAxisAngle(new THREE.Vector3(0, 1, 0), o.r * 3); m4Roof.compose(new THREE.Vector3(o.x, o.y + 0.45, o.z), qRoof, new THREE.Vector3(1, 1, 1)); acM.setMatrixAt(i, m4Roof); });
tankM.castShadow = acM.castShadow = true; scene.add(tankM, acM);
const bMat = new THREE.MeshLambertMaterial({ vertexColors: true });
// facades: window rows above a darker ground-floor band, brighter roofs; windows fade out when the camera is far
bMat.onBeforeCompile = sh => {
  sh.vertexShader = sh.vertexShader.replace("#include <common>", "#include <common>\nvarying vec3 vWPos; varying vec3 vWN; varying float vDist;")
    .replace("#include <project_vertex>", "#include <project_vertex>\nvWPos = (modelMatrix * vec4(transformed, 1.0)).xyz; vWN = normalize(mat3(modelMatrix) * objectNormal); vDist = -mvPosition.z;");
  sh.fragmentShader = sh.fragmentShader.replace("#include <common>", "#include <common>\nvarying vec3 vWPos; varying vec3 vWN; varying float vDist;")
    .replace("#include <color_fragment>", `#include <color_fragment>
      if (abs(vWN.y) < 0.5) {
        vec2 tg = normalize(vec2(-vWN.z, vWN.x)); float u = dot(vWPos.xz, tg);
        float fu = fract(u / 3.4), fv = fract((vWPos.y - 0.4) / 3.3);
        float near = 1.0 - smoothstep(420.0, 820.0, vDist);
        float upper = step(3.8, vWPos.y);
        // window = dark glass with a sky reflection at the top, inside a light frame
        float frame = step(0.20, fu) * step(fu, 0.80) * step(0.24, fv) * step(fv, 0.84) * upper;
        float glass = step(0.24, fu) * step(fu, 0.76) * step(0.28, fv) * step(fv, 0.80) * upper;
        vec3 glassCol = mix(vec3(0.16, 0.20, 0.27), vec3(0.42, 0.52, 0.64), smoothstep(0.55, 0.80, fv));
        diffuseColor.rgb = mix(diffuseColor.rgb, diffuseColor.rgb * 1.08, frame * near);
        diffuseColor.rgb = mix(diffuseColor.rgb, glassCol, glass * near);
        // balcony slab every floor: light band with a shadow line under it
        float slab = step(0.06, fv) * (1.0 - step(0.13, fv)) * upper;
        float under = step(0.13, fv) * (1.0 - step(0.17, fv)) * upper;
        diffuseColor.rgb = mix(diffuseColor.rgb, diffuseColor.rgb * 1.07, slab * near);
        diffuseColor.rgb = mix(diffuseColor.rgb, diffuseColor.rgb * 0.82, under * near);
        // ground floor: darker storefront glass between pillars
        float gf = 1.0 - step(3.4, vWPos.y);
        float shop = gf * step(0.5, vWPos.y) * step(0.12, fu) * step(fu, 0.88) * (1.0 - step(3.0, vWPos.y));
        diffuseColor.rgb = mix(diffuseColor.rgb, diffuseColor.rgb * vec3(0.86, 0.80, 0.72), gf);
        diffuseColor.rgb = mix(diffuseColor.rgb, vec3(0.22, 0.26, 0.30), shop * near * 0.85);
        // roof parapet line at the top of the wall
      } else if (vWN.y > 0.5) { diffuseColor.rgb *= 0.97; }`);
};
const bMesh = new THREE.Mesh(merge(bGeos, true), bMat);
bMesh.castShadow = true; bMesh.receiveShadow = true; scene.add(bMesh);

// trees: rounded crowns, two greens
const crown = new THREE.IcosahedronGeometry(1, 2);
const trees = new THREE.InstancedMesh(crown, new THREE.MeshLambertMaterial({ color: 0xffffff }), D.trees.length);
const m4 = new THREE.Matrix4(), q4 = new THREE.Quaternion(), tc = new THREE.Color();
D.trees.forEach(([x, z], i) => { const r = 3.0 + rnd() * 1.9; m4.compose(new THREE.Vector3(x, r * 0.95 + 1.2, z), q4, new THREE.Vector3(r, r * 0.92, r)); trees.setMatrixAt(i, m4);
  trees.setColorAt(i, tc.copy(col(C.colors.tree)).lerp(col(C.colors.treeDark), rnd() * 0.55)); });
trees.castShadow = true; trees.receiveShadow = true; scene.add(trees);

// cars on every drivable road (body + glass cabin), two lanes per direction on wide roads
const DRIVE = ["motorway", "trunk", "primary", "secondary", "tertiary", "unclassified", "residential", "primary_link", "secondary_link", "tertiary_link", "trunk_link"];
const carRoads = D.roads.filter(r => DRIVE.includes(r.k)).map(r => {
  const cum = [0]; for (let i = 1; i < r.p.length; i++) cum.push(cum[i - 1] + Math.hypot(r.p[i][0] - r.p[i - 1][0], r.p[i][1] - r.p[i - 1][1])); return { r, cum, L: cum[cum.length - 1] };
}).filter(o => o.L > 40);
const carCols = ["#ffffff", "#f4f5f7", "#2b2f36", "#c9ced6", "#1f7cf5", "#e2453c", "#1d2433", "#ffffff"];
const glass = new THREE.MeshLambertMaterial({ color: col("#3a4656") }), bodyG = new THREE.BoxGeometry(2.1, 1.0, 4.6), cabG = new THREE.BoxGeometry(1.8, 0.75, 2.4);
const cars = [];
// the route street gets its own traffic so cars are in frame while the camera follows the dot
{ const rr = { p: D.route, w: 30 }, cum = [0];   // wide virtual lanes keep these cars beside the blue line for (let i = 1; i < rr.p.length; i++) cum.push(cum[i - 1] + Math.hypot(rr.p[i][0] - rr.p[i - 1][0], rr.p[i][1] - rr.p[i - 1][1]));
  if (rr.p.length > 1) carRoads.push(...Array(Math.max(1, Math.round(cum[cum.length - 1] / 120))).fill({ r: rr, cum, L: cum[cum.length - 1] })); }
const totalL = carRoads.reduce((s, o) => s + o.L, 0);
for (let i = 0; i < (C.cars || 0) && carRoads.length; i++) {
  let x = rnd() * totalL, o = carRoads[0]; for (const c of carRoads) { if (x < c.L) { o = c; break; } x -= c.L; }   // spread by road length
  const m = new THREE.Group(), body = new THREE.Mesh(bodyG, new THREE.MeshLambertMaterial({ color: col(carCols[i % carCols.length]) })), cab = new THREE.Mesh(cabG, glass);
  body.position.y = 0.75; cab.position.set(0, 1.55, -0.2); body.castShadow = cab.castShadow = true; m.add(body, cab); scene.add(m);
  const dir = rnd() < .5 ? 1 : -1, lanes = o.r.w >= 18 ? 2 : 1, lane = (o.r.w / 2) * ((Math.floor(rnd() * lanes) + 0.5) / lanes);
  cars.push({ o, m, s0: rnd() * o.L, v: (7 + rnd() * 7) * dir, lane });
}
function along(pts, cum, s) { const L = cum[cum.length - 1]; s = ((s % L) + L) % L; let i = 1; while (i < cum.length - 1 && cum[i] < s) i++;
  const k = (s - cum[i - 1]) / Math.max(cum[i] - cum[i - 1], 1e-6), a = pts[i - 1], b = pts[i]; return { x: a[0] + (b[0] - a[0]) * k, z: a[1] + (b[1] - a[1]) * k, dx: b[0] - a[0], dz: b[1] - a[1] }; }

// route (progressively drawn), puck, pin
const RP = D.route.length > 1 ? D.route : [[-100, 0], [100, 0]];
const rcum = [0]; for (let i = 1; i < RP.length; i++) rcum.push(rcum[i - 1] + Math.hypot(RP[i][0] - RP[i - 1][0], RP[i][1] - RP[i - 1][1]));
const RL = rcum[rcum.length - 1];
const routeAt = p => along(RP, rcum, Math.min(p, 0.9999) * RL);
// the part of the route between progress a and b (the line only shows ahead of the location dot)
function routeSlice(a, b) { const sa = a * RL, sb = b * RL, q0 = routeAt(a), out = [[q0.x, q0.z]];
  for (let i = 1; i < RP.length; i++) { if (rcum[i] <= sa) continue; if (rcum[i] < sb) out.push(RP[i]); else { const q = routeAt(b); out.push([q.x, q.z]); break; } } return out; }
const rEdge = new THREE.Mesh(new THREE.BufferGeometry(), new THREE.MeshBasicMaterial({ color: col(C.colors.routeEdge), side: THREE.DoubleSide }));
const rFill = new THREE.Mesh(new THREE.BufferGeometry(), new THREE.MeshBasicMaterial({ color: col(C.colors.route), side: THREE.DoubleSide }));
scene.add(rEdge, rFill);
const puck = new THREE.Group();
const disc = (r, c, y) => { const m = new THREE.Mesh(new THREE.CircleGeometry(r, 48), new THREE.MeshBasicMaterial({ color: col(c), transparent: true })); m.rotation.x = -Math.PI / 2; m.position.y = y; return m; };
const pulse = disc(12, C.colors.puck, 0.5); pulse.material.opacity = .25;
puck.add(pulse, disc(7.2, "#ffffff", 0.6), disc(5.4, C.colors.puck, 0.7));
// white heading arrow on the dot (points along the route)
const arrowShape = new THREE.Shape([new THREE.Vector2(0, 3.4), new THREE.Vector2(2.5, -2.4), new THREE.Vector2(0, -1.2), new THREE.Vector2(-2.5, -2.4)]);
const arrow = new THREE.Mesh(new THREE.ShapeGeometry(arrowShape), new THREE.MeshBasicMaterial({ color: 0xffffff, side: THREE.DoubleSide }));
arrow.rotation.x = -Math.PI / 2; arrow.position.y = 0.8; arrow.rotation.order = "XYZ"; puck.add(arrow); scene.add(puck);
const end = RP[RP.length - 1];
const pin = new THREE.Group(); pin.position.set(end[0], 0, end[1]);
const pinHead = new THREE.Mesh(new THREE.SphereGeometry(6, 32, 24), new THREE.MeshLambertMaterial({ color: col(C.colors.pin) })); pinHead.position.y = 22;
const pinStem = new THREE.Mesh(new THREE.ConeGeometry(3.2, 14, 24), new THREE.MeshLambertMaterial({ color: col(C.colors.pin) })); pinStem.rotation.x = Math.PI; pinStem.position.y = 13;
pin.add(pinHead, pinStem); pinHead.castShadow = pinStem.castShadow = true; scene.add(pin);
const errC = C.errorCircle ? disc(1, C.colors.error, 0.8) : null, errRing = C.errorCircle ? new THREE.Mesh(new THREE.RingGeometry(.97, 1, 96), new THREE.MeshBasicMaterial({ color: col(C.colors.error), transparent: true })) : null;
if (errC) { errC.material.opacity = .16; errRing.rotation.x = -Math.PI / 2; errRing.position.y = .85; scene.add(errC, errRing); }

// DOM overlays
const B = C.banner, K = C.card, P = C.pin;
const $ = s => document.querySelector(s);
if (B) { $("#banner .dst").textContent = B.distance; $("#banner .st").textContent = B.street;
  $("#arwPath").setAttribute("d", { right: "M4 20V11a3 3 0 0 1 3-3h8V4l6 6-6 6v-4H8v8z", left: "M20 20V11a3 3 0 0 0-3-3H9V4L3 10l6 6v-4h7v8z", straight: "M11 22V8H6l6-6 6 6h-5v14z" }[B.arrow || "right"]); }
if (K) { $("#card .t").textContent = K.title; $("#card .s").textContent = K.subtitle; $("#card .b").textContent = K.button; }
if (P && P.label) $("#pinLabel").textContent = P.label;
const fadeIn = (el, t0, t1) => { const a = clamp01((window.__t - t0) / .45) * (t1 == null ? 1 : 1 - clamp01((window.__t - t1) / .4)); el.style.opacity = a; el.style.transform = el.id === "pinLabel" ? el.style.transform : `translateY(${(1 - eOut(clamp01((window.__t - t0) / .45))) * 24}px)`; el.style.filter = `blur(${(1 - clamp01((window.__t - t0) / .35)) * 10}px)`; };

const keys = C.cameraKeys;
const puckP = t => C.route.puckFrom + (C.route.puckTo - C.route.puckFrom) * ease(clamp01((t - C.route.puckStart) / C.route.puckDur));
function camAt(t) {
  let i = 0; while (i < keys.length - 2 && t > keys[i + 1].t) i++;
  const a = keys[i], b = keys[Math.min(i + 1, keys.length - 1)], u = ease(clamp01((t - a.t) / Math.max(b.t - a.t, 1e-6)));
  // "p": "puck" keeps the camera locked on the moving location dot; a number is a fixed point on the route
  const pOf = k => k.p === "puck" ? puckP(t) : (k.p ?? 0);
  const tgt = k => k.center ? { x: k.center[0], z: k.center[1] } : routeAt(pOf(k));
  const yawOf = k => { if (k.yaw === "route" || k.yaw == null) { const pk = pOf(k), w = .07; const p0 = routeAt(Math.max(pk - w, 0)), p1 = routeAt(Math.min(pk + w, 1)); return Math.atan2(p1.x - p0.x, p1.z - p0.z) / DEG + (k.yawOffset || 0); } return k.yaw + (k.yawOffset || 0); };
  const ta = tgt(a), tb = tgt(b); let ya = yawOf(a), yb = yawOf(b); while (yb - ya > 180) yb -= 360; while (yb - ya < -180) yb += 360;
  return { x: ta.x + (tb.x - ta.x) * u, z: ta.z + (tb.z - ta.z) * u, dist: a.dist + (b.dist - a.dist) * u, pitch: a.pitch + (b.pitch - a.pitch) * u, yaw: ya + (yb - ya) * u };
}
const v = new THREE.Vector3();
function render(t) {
  window.__t = t;
  const cam = camAt(t), pr = cam.pitch * DEG, yr = cam.yaw * DEG;
  camera.position.set(cam.x - Math.sin(yr) * Math.cos(pr) * cam.dist, Math.sin(pr) * cam.dist, cam.z - Math.cos(yr) * Math.cos(pr) * cam.dist);
  camera.lookAt(cam.x, 0, cam.z); camera.updateMatrixWorld(true);
  scene.fog.near = cam.dist * 1.15; scene.fog.far = cam.dist * 3.2;   // haze only near the horizon, at any zoom
  sun.position.set(cam.x - 260, 520, cam.z + 180); sun.target.position.set(cam.x, 0, cam.z); sun.target.updateMatrixWorld();
  const Rt = C.route, dp = eOut(clamp01((t - Rt.drawStart) / Rt.drawDur));
  const pp = puckP(t), q = routeAt(pp), show = dp > pp + 0.002;
  if (show) { const pts = routeSlice(pp, dp); rEdge.geometry.dispose(); rFill.geometry.dispose(); rEdge.geometry = ribbon(pts, Rt.width + 3.5, 0.35); rFill.geometry = ribbon(pts, Rt.width, 0.45); }
  rEdge.visible = rFill.visible = show;
  puck.position.set(q.x, 0, q.z); const pk = (t * .8) % 1; pulse.scale.setScalar(1 + pk * .9); pulse.material.opacity = .28 * (1 - pk);
  const h0 = routeAt(Math.max(pp - .02, 0)), h1 = routeAt(Math.min(pp + .02, 1)); arrow.rotation.z = Math.atan2(h1.x - h0.x, -(h1.z - h0.z)) + Math.PI;
  pin.visible = !P || t >= P.start; pin.scale.setScalar(P ? 0.001 + eOut(clamp01((t - P.start) / .5)) : 1);
  if (errC) { const E = C.errorCircle, k = ease(clamp01((t - E.start) / E.dur)), r = E.rFrom + (E.rTo - E.rFrom) * k, c = E.center || [q.x, q.z];
    errC.position.set(c[0], .8, c[1]); errC.scale.setScalar(r); errRing.position.set(c[0], .85, c[1]); errRing.scale.setScalar(r); errC.visible = errRing.visible = t >= E.start; }
  for (const c of cars) { const a = along(c.o.r.p, c.o.cum, c.s0 + c.v * t), L = Math.hypot(a.dx, a.dz) || 1, s = Math.sign(c.v);
    c.m.position.set(a.x - a.dz / L * c.lane * s, 0.2, a.z + a.dx / L * c.lane * s); c.m.rotation.y = Math.atan2(a.dx * s, a.dz * s); }
  renderer.render(scene, camera);
  if (B) fadeIn($("#banner"), B.start, B.end);
  if (K) fadeIn($("#card"), K.start, K.end);
  if (P && P.label) { v.set(end[0], 34, end[1]).project(camera); const L = $("#pinLabel"); L.style.left = ((v.x + 1) / 2 * 1080) + "px"; L.style.top = ((1 - v.y) / 2 * 1920) + "px"; L.style.opacity = clamp01((t - P.start - .3) / .4); }
}
window.__mapRender = render; render(0); window.__mapReady();
</script>
</body>
</html>
```


---

## Only in the zip (images, fonts, models, libraries)

- `template/city.json` (190 KB)
- `template/lib/three.module.min.js` (654 KB)
- `template/osm-35.7008-51.4105-600.json` (486 KB)
