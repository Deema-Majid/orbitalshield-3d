# OrbitalShield 3D

A space debris avoidance and orbital trajectory simulator that runs in the browser. You fly a spacecraft through a crowded low Earth orbit, watch the collision probability rise as debris closes in, and spend fuel to move out of the way.

**Try it:** https://deema-majid.github.io/orbitalshield-3d/

![The simulator: flight controls on the left, the 3D Earth and spacecraft in the middle, live telemetry on the right](docs/simulator.png)

محاكي ثلاثي الأبعاد لتفادي الحطام الفضائي ومسارات المدارات، يعمل في المتصفح مباشرة. [النسخة العربية من الشرح في الأسفل](#بالعربية).

## What you can do

**Fly the mission.** A 3D Earth with a spacecraft and 160 tracked debris objects in low Earth orbit (300 to 1200 km). Set the orbital altitude, choose a thrust impulse, and execute an avoidance manoeuvre. Every burn raises the orbit and costs propellant you cannot get back.

**Read the telemetry.** Collision probability, miss distance, fuel remaining, orbital speed, period and inclination update live, with an alert banner and an event log for close approaches.

**Switch the level of detail.** Simplified mode explains what is happening in plain words. Scientific mode shows the equations and the numbers behind each readout.

**Explore the physics.** Three smaller interactive panels sit below the simulator:

- Orbital elements: change the semi-major axis and inclination and watch the orbit redraw.
- Kessler syndrome: start a collision cascade and watch the fragment count run away.
- Active debris removal: compare laser ablation, capture nets and robotic arms.

![The three physics panels: orbital elements, a Kessler cascade in progress, and active debris removal](docs/physics.png)

**Weigh fuel against risk.** A chart plots propellant consumed against risk removed for the current thrust setting, next to a mission ledger of burns, total Δv, close approaches and peak collision probability.

![The chart of fuel spent against risk removed, beside the mission ledger](docs/analytics.png)

The page closes with a section on why orbital sustainability matters to the space sector goals of Saudi Vision 2030.

## The physics

The model is deliberately simple so the relationships stay visible: two-body motion, circular orbits and impulsive burns.

| Quantity | Model used |
| --- | --- |
| Orbital speed | v = √(μ / r), with μ = 398600.4418 km³/s² and r = 6371 km + altitude |
| Orbital period | T = 2π √(r³ / μ) |
| Altitude change from a burn | Δa = 2a·Δv / v (tangential burn, near-circular orbit) |
| Collision probability | Pc = exp(−d² / 2σ²), with d the miss distance and σ = 160 km |
| Propellant | 0.12 % of the tank per m/s of Δv, about 833 m/s in total |
| Risk reduction curve | 1 − exp(−Δv / 52), which saturates while fuel cost stays linear |

## What it does not model

This is a teaching tool, not a flight dynamics package.

- Orbits are circular. There is no eccentricity, drag, J2 perturbation or third-body gravity.
- The debris field is generated at random, not loaded from a real catalogue.
- The collision probability formula is a simplified screening model, not the covariance-based method operators use.
- The Kessler panel is a 2D illustration of a cascade, not a population model.
- Altitude is exaggerated three times in the 3D view so orbits are readable against the Earth.

## Controls

| Action | How |
| --- | --- |
| Take the camera | Click the 3D viewport |
| Rotate | Drag |
| Zoom | Scroll |
| Release the camera | Click outside the viewport, or press Esc |

Clicking outside the viewport gives scrolling back to the page.

## Run it locally

The whole project is one file, `index.html`, with no build step.

```bash
git clone https://github.com/Deema-Majid/orbitalshield-3d.git
cd orbitalshield-3d
python -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` directly in a browser also works.

You need an internet connection, because the page loads its libraries and fonts from CDNs, and a browser with WebGL.

## Built with

- [Three.js](https://threejs.org/) r128 with OrbitControls for the 3D scene
- Canvas 2D for the physics panels and the chart
- [Tailwind CSS](https://tailwindcss.com/) (CDN build) for layout
- Inter and Orbitron from Google Fonts

The Earth surface, glow sprites and star field are generated in code, so the project ships no image files.

## Author

Deema Majid AlMaarik · [Portfolio](https://deema-majid.github.io/deema-portfolio/) · [GitHub](https://github.com/Deema-Majid)

---

<div dir="rtl">

## بالعربية

**OrbitalShield 3D** محاكي تعليمي يعمل في المتصفح. تقودين مركبة فضائية في مدار أرضي منخفض مزدحم بالحطام، وتراقبين احتمال التصادم وهو يرتفع كلما اقترب الحطام، ثم تحرقين وقودًا لرفع المدار والابتعاد.

**جرّبيه:** https://deema-majid.github.io/orbitalshield-3d/

### ماذا يحتوي

- محاكاة ثلاثية الأبعاد للأرض ومركبة و160 جسمًا من الحطام على ارتفاع 300 إلى 1200 كم، مع التحكم في ارتفاع المدار وقوة الدفع وتنفيذ مناورة التفادي.
- قراءات حية: احتمال التصادم، مسافة الاقتراب، الوقود المتبقي، سرعة المدار، زمن الدورة، وسجل للأحداث.
- وضعان للعرض: مبسّط يشرح بالكلمات، وعلمي يعرض المعادلات والأرقام.
- ثلاث لوحات تفاعلية للفيزياء: العناصر المدارية، متلازمة كيسلر (تتابع التصادمات)، وطرق إزالة الحطام (الليزر، الشبكة، الذراع الآلية).
- رسم بياني يقارن الوقود المصروف بالخطر الذي أُزيل، وسجل للمهمة.
- قسم يربط استدامة المدارات بأهداف قطاع الفضاء في رؤية السعودية 2030.

### حدود النموذج

النموذج مبسّط للتعليم: حركة جسمين، مدارات دائرية، ودفعات لحظية. لا يحسب مقاومة الغلاف الجوي ولا الاضطرابات المدارية، والحطام مولَّد عشوائيًا وليس من فهرس حقيقي، ومعادلة احتمال التصادم تقريبية وليست الطريقة التي يستخدمها مشغّلو الأقمار. واجهة المحاكي نفسها باللغة الإنجليزية.

### التشغيل

المشروع ملف واحد `index.html` بلا خطوات بناء. افتحيه في متصفح يدعم WebGL مع اتصال بالإنترنت، لأن المكتبات والخطوط تُحمَّل من الشبكة.

</div>
