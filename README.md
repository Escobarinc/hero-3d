# Hero 3D – scroll weby postav (cvičný fanouškovský projekt)

Tři postavy ve 3D na jedné stránce, každá má vlastní „stránku“ (adresu) a přepíná se nahoře v menu:

| Kategorie | Postava | Adresa |
|---|---|---|
| Obleky | Iron Man | `#iron-man` |
| Hrdinové | Spider-Man | `#spider-man` |
| Padouši | Doom | `#doom` |

Kamera obchází postavu podle scrollu (6 záběrů), v jedné sekci se rozsvítí světla a dole se dá přebarvit oblek. Postaveno na three.js 0.170 a GSAP ScrollTrigger. Všechno je v `index.html`, postavy se upravují v objektu `CHARS`.

**Nekomerční fanouškovský projekt pro výuku, bez vztahu k Marvel / Disney. Postavy jsou chráněné značky Marvelu.**

## 3D modely a licence
- „Iron Man“ od Grant Riley – https://sketchfab.com/3d-models/iron-man-69dde1ad49e94852984e3d83928efd65 – CC BY-NC 4.0 (https://creativecommons.org/licenses/by-nc/4.0/)
- „Spider-Man No Way Home | Spider-Man Upgraded“ od Capi – https://sketchfab.com/3d-models/spider-man-no-way-home-spider-man-upgraded-784509ea559944e18b97ac4c070ff563 – CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)
- „Victor von Doom“ od Little Cammie – https://sketchfab.com/3d-models/victor-von-doom-ad36ba22e3744acdaf4d724b58408a6a – CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)
- „Avengers logo“ (3D) od TAIGA-ZOE – https://sketchfab.com/3d-models/avengers-logo-d3424aebce0b4ba2a3b65d25da8c4fe2 – CC BY 4.0. Logo Avengers je ochranná známka Marvelu.

Úpravy: zmenšené textury (max 2048 px, JPEG), sloučené duplicitní textury, přebarvování v prohlížeči.

## Spuštění u sebe
`python3 -m http.server 5182` v této složce a otevřít http://localhost:5182
