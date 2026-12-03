# Ballistics 2D – Blackboard / Balistik 2D – Kara Tahta

A single-file, browser-based exterior ballistics simulator drawn like chalk on a blackboard. Fire anything from a stone or a potato to a 9 mm bullet, a 120 mm APFSDS dart, an electromagnetic railgun slug or the 800 mm Schwerer Gustav shell, and watch it fly over a curved, rotating Earth.

It is the 2D companion of [LEO SIM](https://github.com/FRKNHWK/leo-sim).

![Screenshot](screenshot.png)

**Live demo:** [ballistic.hawxaerospace.workers.dev](https://ballistic.hawxaerospace.workers.dev/)

## Features

- **Real physics:** point-mass gravity (GM/r²) on a curved Earth, integrated with RK4; optional Earth rotation (equatorial plane, east/west shots).
- **Aerodynamic drag:** F = ½·ρ·v²·C_d·A with a Mach-dependent G7-like drag curve, nose-shape factor, long-body skin friction and an exponential atmosphere up to the Kármán line (100 km). Can be switched off.
- **Heating and breakup:** the projectile heats toward the stagnation (recovery) temperature and radiates; it breaks up in the air when it exceeds its material's temperature limit **or** when the nose stagnation pressure exceeds the material's strength.
- **Shock waves:** a detached bow shock appears in the transonic range and attaches to the tip as a Mach cone (half-angle asin(1/M)) at supersonic speeds; it fades out in thin air toward 100 km.
- **Projectile designer:** diameter (5 mm – 80 cm), length (10 mm – 4 m), nose ratio and ogive / cone nose; mass follows volume × density.
- **14 materials:** ABS plastic, potato, paper, wood, lead, aluminium, glass, brass, granite, steel, titanium, carbon-carbon, ZrB₂ ceramic, tungsten.
- **Presets:** stone chunk, potato (spud gun), 9 mm, 5.56 NATO, 7.62 NATO, 75 mm M72 AP, 120 mm APFSDS, US Navy railgun, 155 mm howitzer, 420 mm Big Bertha, 800 mm Schwerer Gustav.
- **Read-outs:** live speed, altitude and temperature; range, flight time, impact Mach number and impact energy at the landing point (impact speed turns green below ~61 m/s, the approximate skin-penetration threshold); muzzle energy.
- **Controls:** drag the aim circle behind the projectile like a slingshot to set the angle and direction; chalk speed slider (0 – Mach 10); adjustable launch height; time warp up to ×100; last three trails kept for comparison.
- **TR / EN** language toggle.
- No dependencies, no build step – one HTML file: `2D-Ballistics.html`.

## Run

Try it online at **[ballistic.hawxaerospace.workers.dev](https://ballistic.hawxaerospace.workers.dev/)**, or download `2D-Ballistics.html` and open it in any modern browser.

To host it yourself, any static host works (Cloudflare Workers, GitHub Pages, Netlify…). Some hosts expect the page to be named `index.html`; rename it if needed.

## Model limitations

This is an educational simulator, not a fire-control tool.

- The projectile is a point mass that always flies nose-first: no yaw, spin, tumbling, lift or wind.
- Drag uses one generic curve scaled by nose shape; real projectiles differ (boat tails, ballistic caps, fins).
- Heating and strength limits are simplified "effective" values.
- Some preset dimensions are not public (e.g. the railgun flight body) and were estimated to match published range and speed figures.

## License

[MIT](LICENSE)

---

## Türkçe

Tarayıcıda çalışan, tek dosyalık, kara tahtaya tebeşirle çizilmiş gibi görünen bir dış balistik simülatörü. Taştan ve patatesten 9 mm mermiye, 120 mm APFSDS'e, railgun'a ve 800 mm'lik Schwerer Gustav mermisine kadar her şeyi eğri ve dönen bir Dünya üzerinde fırlatabilirsin.

[LEO SIM](https://github.com/FRKNHWK/leo-sim)'in 2D kardeşi.

**Öne çıkanlar:** gerçek kütle çekimi ve Dünya eğriliği, Mach'a bağlı hava direnci, ısınma ve basınçla parçalanma, transonik ve süpersonik şok dalgaları, çap/boy/burun ayarlı mermi tasarımcısı, 14 malzeme, 11 hazır mermi, sapan gibi çekilen nişan dairesi, TR/EN dil desteği.

**Canlı demo:** [ballistic.hawxaerospace.workers.dev](https://ballistic.hawxaerospace.workers.dev/)

**Çalıştırma:** `2D-Ballistics.html` dosyasını indirip tarayıcıda aç.

**Sınırlamalar:** Mermi her zaman burnu önde uçan bir nokta kütle kabul edilir; yalpalama, dönme ve rüzgâr yoktur. Bazı hazır mermilerin ölçüleri tahminidir. Eğitim amaçlıdır.

Lisans: MIT
