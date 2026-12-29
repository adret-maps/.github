<a href="https://adret.it">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/adret-maps/.github/main/profile/adret-dark.webp">
    <img src="https://raw.githubusercontent.com/adret-maps/.github/main/profile/adret-light.webp" alt="Adret: mountain data from many sources, on one map. The 3D map on a computer, and a trail with its walking time and avalanche danger on a phone." width="100%">
  </picture>
</a>

[Adret](https://adret.it) is a hiking map of Italy that brings public mountain data together: trails, huts, weather, avalanche bulletins and alerts, each with its source and date. It is in open beta on the web, Android and iOS.

**[adret.it](https://adret.it)** · [Get the app](https://adret.it/en/app) · [Guide](https://adret.it/en/guide) · [Data sources](https://adret.it/en/sources) · [Status](https://status.adret.it)

## Open source

The app's own repository is private. These parts are useful on their own:

| Repository                                                   | What it is                                                                                                 | Licence                          |
| :----------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------- | :------------------------------- |
| [valhalla-wasm](https://github.com/adret-maps/valhalla-wasm) | The Valhalla routing engine compiled to WebAssembly, for offline routing in browsers, Web Workers and Node | MIT                              |
| [hiking-time](https://github.com/adret-maps/hiking-time)     | A preprint on personalising walking-time estimates, with its data and reproducible analysis                | MIT (code), CC BY 4.0 (research) |
| [adret-status](https://github.com/adret-maps/adret-status)   | Uptime monitor and public status page, built with Upptime                                                  | MIT                              |

Adret is built with [OpenStreetMap](https://www.openstreetmap.org/copyright) data and with open-source projects such as MapLibre, Valhalla, Photon, Martin and PostGIS.

## Contact

- A problem with one of these repositories: open an issue there.
- The app or the website: [info@adret.it](mailto:info@adret.it)
- A security problem: [security@adret.it](mailto:security@adret.it)
