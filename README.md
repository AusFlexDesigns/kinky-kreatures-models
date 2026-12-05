# kinky-kreatures-models

Web versions of the Kinky Kreatures 3D toy models, served by GitHub Pages for the product-page viewer on
[kinkykreatures.au](https://www.kinkykreatures.au). The viewer code lives in
[kinky-kreatures-3d](https://github.com/AusFlexDesigns/kinky-kreatures-3d).

- `models/<toy>/manifest.json` – sizes, bases and measurements for one toy
- `models/<toy>/*.kkm` – scrambled, low-detail display models (they only decode inside the viewer)
- `models/<toy>/*-ar.glb` – AR models for phones
- `models/_refs/` – the soda and Monster cans used for scale (same models as `models/cans/`)

Mould-quality files never go in this repository.
