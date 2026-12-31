<a href="https://noxis-soon.vercel.app"><img src="docs/screenshots/hero.jpg" width="100%" alt="NOXIS landing page. Stop guessing. Start automating. Ship what matters."></a>

# NOXIS

**Engineering better business.** This is the launch site for Noxis, which builds custom software and SaaS products. It is one hand-written page: no framework, no build step, and a lot of attention to motion.

**[See it live](https://noxis-soon.vercel.app)**

`HTML` `CSS` `JavaScript` `GSAP` `Vercel`

<br>

## A look inside

<img src="docs/screenshots/services.jpg" width="100%" alt="Services section: Think Systems, Build With Purpose, Evolve Constantly">

<img src="docs/screenshots/retailiq.jpg" width="100%" alt="RetailIQ product section with a dashboard preview">

<table>
<tr>
<td width="34%"><img src="docs/screenshots/mobile.jpg" alt="The landing page on a phone"></td>
<td>

### Made for the small screen too

The navigation collapses into a compact pill, the headline reflows, and the service cards light up as you scroll, because a phone has no hover.

</td>
</tr>
</table>

<br>

## Details worth noticing

- **The logo draws itself.** The preloader traces the Noxis mark as an SVG path, then fills it in.
- **The headline keeps rewriting itself.** GSAP animates the key word one character at a time.
- **Buttons lean towards the cursor.** A small magnetic effect gives the main actions some weight.
- **Sections arrive as you reach them**, using `IntersectionObserver`.
- **Motion is optional.** Visitors who ask their system for reduced motion get a calmer page.
- **It is ready to share.** Open Graph, Twitter card and search metadata are in place.

The page also introduces **RetailIQ**, a retail product covering inventory, point of sale, analytics and customer loyalty.

<br>

## Run it

There is nothing to install. The page loads its images from `/assets`, so serve the `PREVIEW` folder:

```bash
git clone https://github.com/maliyah003/NOXIS-SOON.git
cd NOXIS-SOON/PREVIEW
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

| File | What it is |
|:--|:--|
| `PREVIEW/index.html` | The whole page: markup, styles and scripts |
| `PREVIEW/assets` | Logos, favicon and product images |

<br>

---

Built by **[Malindu Gimhana](https://github.com/maliyah003)** · [Portfolio](https://www.malindugimhana.me) · [LinkedIn](https://www.linkedin.com/in/malindu-gimhana-700302224/)
