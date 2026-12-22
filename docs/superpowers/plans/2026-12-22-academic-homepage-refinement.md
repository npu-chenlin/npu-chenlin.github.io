# Academic Homepage Refinement Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Turn the existing single-page academic homepage into a cleaner, more natural scholar profile while preserving all publications, rankings, media, and interactive features.

**Architecture:** Keep the existing static HTML/CSS/JavaScript architecture. Rewrite profile and project copy in `index.html`, replace every abstract disclosure with one publication-specific summary, and refine the existing selectors in `styles.css`; no build step or dependency is introduced.

**Tech Stack:** HTML5, CSS3, vanilla JavaScript, Python 3 local HTTP server, Kimi WebBridge with Chrome DevTools Protocol for responsive and interaction verification.

## Global Constraints

- Modify only `index.html`, `styles.css`, and the approved design/plan documents.
- Keep the existing single-page structure, publication order, author highlighting, CCF/JCR badges, external links, image modal, embedded video, local video, and comparison slider.
- Replace every `Show Abstract` control and full abstract with exactly one English `<p class="pub-summary">` for each of the 18 publications.
- Add the same summary element to BendTwin and FusionGaussian, which currently have no abstract.
- Preserve factual claims supported by the existing page; do not invent degrees, dates, awards, results, or project capabilities.
- Use the existing Inter and Source Serif 4 fonts and CSS custom-property pattern.
- Do not add packages, test scaffolding, or build tooling.
- Do not commit or push unless the user explicitly requests it after implementation.
- Verify the delivered page through Kimi WebBridge at desktop and mobile sizes, including real interactions and runtime errors.

---

## File Map

- Modify `index.html`: shorten About and Experience copy, add 18 publication summaries, remove obsolete abstract-toggle JavaScript.
- Modify `styles.css`: establish lighter section hierarchy, smaller publication thumbnails, subtle badges, compact projects, and responsive layouts.
- Reference `docs/superpowers/specs/2026-12-22-academic-homepage-refinement-design.md`: approved content and visual decisions.
- No production files are created.

### Task 1: Rewrite Homepage Content and Publication Summaries

**Files:**
- Modify: `index.html:41-70` (About and Education)
- Modify: `index.html:92-469` (18 publication entries)
- Modify: `index.html:472-590` (Experience)
- Modify: `index.html:607-620` (obsolete abstract JavaScript)

**Interfaces:**
- Consumes: existing `.publication`, `.pub-content`, `.authors`, `.work-description`, and `.project-content` elements.
- Produces: exactly 18 `.pub-summary` paragraphs; zero `.toggle-abstract`, `.abstract`, and `toggleAbstract` occurrences; unchanged image, slider, and modal APIs.

- [ ] **Step 1: Run the structural audit and confirm that it fails before editing**

Run from the repository root:

```bash
python - <<'PY'
from pathlib import Path
html = Path('index.html').read_text(encoding='utf-8')
summaries = html.count('class="pub-summary"')
controls = html.count('toggleAbstract')
assert summaries == 18, f'expected 18 publication summaries, found {summaries}'
assert controls == 0, f'expected no abstract-toggle references, found {controls}'
print('content structure checks passed')
PY
```

Expected: FAIL with `AssertionError: expected 18 publication summaries, found 0`.

- [ ] **Step 2: Replace the three About paragraphs with two natural paragraphs**

In `index.html`, replace lines 43-45 with:

```html
            <p>I am a Ph.D. candidate in Aeronautical and Astronautical Science and Technology at Northwestern Polytechnical University, advised by <a href="http://www.adv-ci.com/blog/" target="_blank">Prof. Shuhui Bu</a>. My research focuses on differentiable rendering, SLAM, and 3D reconstruction, with recent interests in open-vocabulary scene representations and vision-language-action models.</p>
            <p>Alongside my research, I work with startup teams to turn SLAM and 3D reconstruction methods into deployed systems for UAV mapping and multi-agent collaboration. I enjoy working across research and engineering, from developing new methods to building reliable hardware and software for real-world use.</p>
```

Leave the existing Education entries and dates unchanged.

- [ ] **Step 3: Replace each abstract disclosure with its publication-specific summary**

For every publication that currently contains a `button.toggle-abstract` followed by `p.abstract`, delete both elements and insert the corresponding line below immediately after `p.authors`. For BendTwin and FusionGaussian, insert the corresponding line immediately after `p.authors` without deleting anything else.

```html
                        <p class="pub-summary">LargeGS uses view-adaptive training to accelerate host-offloaded 3D Gaussian splatting for UAV scenes with tens of millions of Gaussians.</p>
                        <p class="pub-summary">BendTwin introduces bending-aware differentiable spring-mass models to reconstruct sparse physical structures from dense observations.</p>
                        <p class="pub-summary">InfoLoD combines training-data-free distillation with hardware-aware level-of-detail streaming to render large-scale 3D Gaussian scenes in real time on memory-limited GPUs.</p>
                        <p class="pub-summary">CPEN enforces photometric consistency between bi-temporal images to improve remote sensing change detection under complex illumination.</p>
                        <p class="pub-summary">CoMA-SLAM distributes multi-agent Gaussian SLAM to improve geometric consistency while reducing communication bandwidth by 99.8% over centralized approaches.</p>
                        <p class="pub-summary">GauS-SLAM combines 2D Gaussian surfels with surface-aware depth rendering for accurate RGB-D tracking and high-fidelity mapping.</p>
                        <p class="pub-summary">FusionGaussian applies incremental 3D Gaussian splatting to large-scale aerial photogrammetry.</p>
                        <p class="pub-summary">Cluster-ALIV fuses LiDAR, inertial, and visual measurements for real-time multi-UAV reconstruction in GNSS-denied environments with weak cross-agent co-visibility.</p>
                        <p class="pub-summary">CODE combines visual odometry, UWB measurements, and co-visibility observations for metric-scale online dense mapping and co-localization across multiple UAVs.</p>
                        <p class="pub-summary">G²-Mapping supports monocular, RGB-D, and LiDAR-inertial-visual systems through Gaussian mapping with differentiable depth-and-color optimization.</p>
                        <p class="pub-summary">OriLoc estimates orientation and mines hard samples to enable cross-view geolocalization with limited fields of view and arbitrary orientations.</p>
                        <p class="pub-summary">AutoFusion combines visual geolocation with real-time map fusion for multi-UAV dense reconstruction in GNSS-denied environments.</p>
                        <p class="pub-summary">CurriculumLoc uses multistage curriculum learning to refine cross-domain geolocalization across increasingly large domain gaps.</p>
                        <p class="pub-summary">HybridFusion registers cross-source point clouds in outdoor scenes through a coarse-to-fine pipeline robust to varying sensor densities and viewpoints.</p>
                        <p class="pub-summary">A real-time framework combines orthophoto mosaicing with point-supervised learning for onboard UAV tree detection and counting.</p>
                        <p class="pub-summary">RTSfM performs online sequential structure from motion on low-overlap aerial imagery to produce georeferenced mosaics, dense point clouds, and DSMs in real time.</p>
                        <p class="pub-summary">Svar provides a lightweight C++ header with a unified, dynamically typed interface for sharing functions and objects across programming languages.</p>
                        <p class="pub-summary">DenseFusion enables resource-constrained UAVs to build large-scale dense point clouds and DSMs online.</p>
```

Assign the summaries in the existing publication order: LargeGS, BendTwin, InfoLoD, CPEN, CoMA-SLAM, GauS-SLAM, FusionGaussian, Cluster-ALIV, CODE, G²-Mapping, OriLoc, AutoFusion, CurriculumLoc, HybridFusion, Fast Tree Detection, RTSfM, Svar, DenseFusion.

- [ ] **Step 4: Shorten Experience and project descriptions without changing structure**

Replace the SIBITU `p.work-description` with:

```html
                <p class="work-description">I lead the development of real-time SLAM and SfM mapping software that produces orthoimages, elevation models, and dense point clouds on Linux and Windows. The system has been deployed at universities and research institutes.</p>
```

Replace the four SIBITU project descriptions, in their existing order, with:

```html
                            <p>Real-time UAV processing that produces orthoimages and digital elevation models from sequential aerial imagery.</p>
                            <p>Collaborative multi-UAV reconstruction that fuses overlapping imagery into large-area 3D models and point clouds.</p>
                            <p>Decentralized coordination for autonomous formation flight and adaptation to changing environments.</p>
                            <p>Agent-based mission planning and coordination for complex UAV formation operations.</p>
```

Replace the CVLife `p.work-description` with:

```html
                <p class="work-description">I work with the Computer Vision Life platform on 3DGS and LiDAR-inertial-visual reconstruction, and led the SLAMiBot product from synchronized multi-sensor hardware to mobile software and post-processing.</p>
```

Replace the three CVLife project descriptions, in their existing order, with:

```html
                            <p>A hardware-synchronized LiDAR, camera, and RTK device with configurable exposure and white balance.</p>
                            <p>Field software for real-time colorized point-cloud visualization, device control, and system monitoring.</p>
                            <p>A scanning gimbal that adjusts its sweep using flight altitude and speed to maintain consistent coverage.</p>
```

Replace the quantitative-investment description with:

```html
                <p class="work-description">I built and operate an automated quantitative trading system covering data acquisition, strategy research, backtesting, execution, and performance analysis.</p>
```

- [ ] **Step 5: Remove the obsolete abstract-toggle function**

Delete this complete block from the inline script in `index.html`:

```javascript
        function toggleAbstract(button) {
            const abstract = button.nextElementSibling;
            const isExpanded = abstract.classList.contains('expanded');

            if (isExpanded) {
                abstract.classList.remove('expanded');
                button.textContent = 'Show Abstract';
            } else {
                abstract.classList.add('expanded');
                button.textContent = 'Hide Abstract';
            }
        }
```

Keep `openModal`, `closeModal`, the Escape handler, and the slider initialization unchanged.

- [ ] **Step 6: Run the content and DOM-structure checks**

Run:

```bash
python - <<'PY'
from html.parser import HTMLParser
from pathlib import Path

class Audit(HTMLParser):
    def __init__(self):
        super().__init__()
        self.publications = 0
        self.summaries = 0
        self.abstracts = 0
        self.images = []
    def handle_starttag(self, tag, attrs):
        attrs = dict(attrs)
        classes = attrs.get('class', '').split()
        if tag == 'article' and 'publication' in classes:
            self.publications += 1
        if tag == 'p' and 'pub-summary' in classes:
            self.summaries += 1
        if 'abstract' in classes or 'toggle-abstract' in classes:
            self.abstracts += 1
        if tag == 'img' and 'src' in attrs:
            self.images.append(attrs['src'])

html = Path('index.html').read_text(encoding='utf-8')
audit = Audit()
audit.feed(html)
assert audit.publications == 18, audit.publications
assert audit.summaries == 18, audit.summaries
assert audit.abstracts == 0, audit.abstracts
assert 'toggleAbstract' not in html
assert 'expected to graduate' not in html
assert len(audit.images) == len(set(audit.images)), 'unexpected duplicate image source'
for src in audit.images:
    assert src and (src.startswith('http') or Path(src).is_file()), f'missing image: {src}'
print('content checks passed: 18 publications, 18 summaries, 0 abstract controls')
PY
```

Expected: `content checks passed: 18 publications, 18 summaries, 0 abstract controls`.

### Task 2: Apply the Clean Academic Visual System

**Files:**
- Modify: `styles.css:1-617`
- Modify: `index.html:30-41` (sticky navigation placement)

**Interfaces:**
- Consumes: the existing class names plus `.pub-summary` produced by Task 1.
- Produces: the same responsive selector API; no HTML or JavaScript dependency on removed `.abstract` or `.toggle-abstract` styles.

- [ ] **Step 1: Run the style audit and confirm that it fails before editing**

Run:

```bash
python - <<'PY'
from pathlib import Path
css = Path('styles.css').read_text(encoding='utf-8')
assert '.pub-summary' in css, 'publication summary style is missing'
assert 'flex: 0 0 168px;' in css, 'compact publication media size is missing'
assert '.toggle-abstract' not in css, 'obsolete abstract styles remain'
print('style checks passed')
PY
```

Expected: FAIL with `AssertionError: publication summary style is missing`.

- [ ] **Step 2: Lighten global, header, section, and Education styles**

Apply these exact block replacements in `styles.css`.

Replace `:root` with:

```css
:root {
    --text: #20252b;
    --muted: #66707a;
    --link: #245d91;
    --link-hover: #153f67;
    --border: #e8e9e7;
    --soft: #f6f6f3;
    --max-width: 980px;
    --serif: 'Source Serif 4', Georgia, 'Times New Roman', serif;
    --sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
}
```

Replace `.site-header`, `.header-inner`, and `.profile-image img` with:

```css
.site-header {
    padding-top: 48px;
}

.header-inner {
    display: flex;
    align-items: center;
    gap: 32px;
    padding-bottom: 30px;
}

.profile-image img {
    width: 120px;
    height: 120px;
    border-radius: 50%;
    object-fit: cover;
    cursor: pointer;
    display: block;
}
```

Replace `.site-nav` and `.nav-inner` with:

```css
.site-nav {
    position: sticky;
    top: 0;
    background: rgba(255, 255, 255, 0.94);
    backdrop-filter: blur(8px);
    border-top: 1px solid var(--border);
    border-bottom: 1px solid var(--border);
    z-index: 50;
}

.nav-inner {
    display: flex;
    gap: 28px;
    padding-top: 10px;
    padding-bottom: 10px;
    font-size: 0.88rem;
}
```

Replace `.section`, `.section h2`, and `.section > p` with:

```css
.section {
    padding: 48px 0 4px;
}

.section h2 {
    font-family: var(--serif);
    font-size: 1.65rem;
    font-weight: 600;
    margin-bottom: 20px;
}

.section > p {
    max-width: 860px;
    margin-bottom: 14px;
}
```

Replace `.education-item` and `.education-item:last-child` with:

```css
.education-item {
    padding: 7px 0;
}
```

- [ ] **Step 3: Refine publication media, typography, summaries, badges, and links**

Replace `.year-group` through `.pub-content` with:

```css
.year-group {
    margin-bottom: 34px;
}

.year-group > h3 {
    font-family: var(--serif);
    font-size: 1.2rem;
    font-weight: 600;
    color: var(--muted);
    margin-bottom: 4px;
}

.publication {
    display: flex;
    gap: 22px;
    padding: 24px 0;
}

.pub-image {
    flex: 0 0 168px;
    width: 168px;
}

.pub-image img {
    width: 100%;
    aspect-ratio: 4 / 3;
    object-fit: cover;
    border-radius: 6px;
    cursor: pointer;
    display: block;
}

.pub-placeholder {
    width: 100%;
    aspect-ratio: 4 / 3;
    border-radius: 6px;
    background: var(--soft);
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: var(--serif);
    font-weight: 600;
    color: var(--muted);
    font-size: 1rem;
    text-align: center;
    padding: 8px;
}

.pub-content {
    flex: 1;
    min-width: 0;
}
```

Replace `.pub-title`, `.authors`, `.pub-meta`, `.venue`, `.ccf-rank, .sci-rank`, `.ccf-a`, `.title-links`, and `.title-links a` with:

```css
.pub-title {
    font-family: var(--serif);
    font-size: 1.12rem;
    font-weight: 600;
    line-height: 1.38;
    margin-bottom: 6px;
}

.authors {
    font-size: 0.88rem;
    line-height: 1.55;
    color: var(--muted);
    margin-bottom: 8px;
}

.pub-summary {
    max-width: 690px;
    color: #4f5963;
    font-size: 0.9rem;
    line-height: 1.6;
    margin-bottom: 10px;
}

.pub-meta {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 7px;
    font-size: 0.85rem;
    margin-bottom: 8px;
}

.venue {
    font-style: italic;
    font-weight: 500;
    color: var(--text);
}

.year {
    color: var(--muted);
}

.ccf-rank,
.sci-rank {
    font-size: 0.7rem;
    line-height: 1.5;
    letter-spacing: 0.02em;
    padding: 1px 6px;
    border-radius: 3px;
    color: #68707a;
    background: #f4f4f2;
}

.ccf-a {
    color: #875237;
    background: #f8f1eb;
}

.title-links {
    display: flex;
    flex-wrap: wrap;
    gap: 14px;
    font-size: 0.86rem;
}

.title-links a {
    text-decoration: underline;
    text-decoration-color: #c8d4df;
    text-underline-offset: 3px;
}

.title-links a:hover {
    text-decoration-color: var(--link);
}
```

Delete the complete `.toggle-abstract`, `.toggle-abstract:hover`, `.abstract`, and `.abstract.expanded` blocks.

- [ ] **Step 4: Compact Experience while preserving all media and interactions**

Replace `.work-item` through `.video-container iframe` with:

```css
.work-item {
    padding: 22px 0;
}

.work-header {
    display: flex;
    align-items: center;
    gap: 12px;
    margin-bottom: 10px;
}

.company-logo {
    width: 36px;
    height: 36px;
    object-fit: contain;
    border-radius: 5px;
}

.work-header h3 {
    font-family: var(--serif);
    font-size: 1.1rem;
    font-weight: 600;
    line-height: 1.4;
}

.work-period {
    font-size: 0.84rem;
    color: var(--muted);
}

.work-description {
    max-width: 850px;
    font-size: 0.92rem;
    margin-bottom: 22px;
}

.work-projects {
    display: flex;
    flex-direction: column;
    gap: 22px;
}

.project-item {
    display: grid;
    grid-template-columns: minmax(0, 1fr) 260px;
    gap: 24px;
    align-items: start;
}

.project-content {
    min-width: 0;
}

.project-content h4 {
    font-family: var(--serif);
    font-size: 1rem;
    font-weight: 600;
    margin-bottom: 4px;
}

.project-content p {
    font-size: 0.88rem;
    line-height: 1.6;
    color: var(--muted);
}

.project-media {
    width: 260px;
    max-width: 100%;
}

.project-media img,
.project-media video {
    width: 100%;
    display: block;
    border-radius: 6px;
    cursor: pointer;
}

.video-container iframe {
    display: block;
    border: 0;
    border-radius: 6px;
}
```

Keep the comparison-slider, footer, and modal blocks unchanged.

- [ ] **Step 5: Replace responsive rules with single-column mobile behavior**

Replace both existing media queries with:

```css
@media (max-width: 720px) {
    .site-header {
        padding-top: 32px;
    }

    .header-inner {
        flex-direction: column;
        text-align: center;
        gap: 18px;
    }

    .profile-links {
        justify-content: center;
    }

    .nav-inner {
        gap: 22px;
        overflow-x: auto;
        white-space: nowrap;
    }

    .section {
        padding-top: 38px;
    }

    .publication {
        flex-direction: column;
        gap: 14px;
        padding: 22px 0;
    }

    .pub-image {
        flex: none;
        width: 100%;
        max-width: 360px;
    }

    .project-item {
        grid-template-columns: minmax(0, 1fr);
        gap: 12px;
    }

    .project-media {
        width: 100%;
        max-width: 420px;
    }
}

@media (max-width: 520px) {
    .container {
        padding: 0 18px;
    }

    .profile-info h1 {
        font-size: 2rem;
    }

    .education-header {
        flex-direction: column;
        gap: 0;
    }

    .news-list li {
        gap: 12px;
    }

    .pub-title {
        font-size: 1.08rem;
    }
}
```

- [ ] **Step 6: Move the sticky navigation outside the header containment**

In `index.html`, place the existing navigation immediately after the header and before the main content. Keep the navigation markup unchanged:

```html
    </header>

    <nav class="site-nav">
        <div class="container nav-inner">
            <a href="#about">About</a>
            <a href="#news">News</a>
            <a href="#publications">Publications</a>
            <a href="#experience">Experience</a>
        </div>
    </nav>

    <main class="container">
```

This makes the navigation a direct `body` child, allowing `position: sticky` to remain at viewport top after scrolling beyond the header.

- [ ] **Step 7: Run static style checks**

Run:

```bash
python - <<'PY'
from pathlib import Path
css = Path('styles.css').read_text(encoding='utf-8')
for required in ('.pub-summary', 'flex: 0 0 168px;', 'aspect-ratio: 4 / 3;', '@media (max-width: 720px)', 'grid-template-columns: minmax(0, 1fr) 260px;'):
    assert required in css, f'missing style: {required}'
for obsolete in ('.toggle-abstract', '.abstract.expanded', 'border-bottom: 1px dashed', 'flex: 0 0 200px;'):
    assert obsolete not in css, f'obsolete style remains: {obsolete}'
assert css.count('{') == css.count('}'), 'unbalanced CSS braces'
print('style checks passed')
PY
```

Expected: `style checks passed`.

### Task 3: Verify the Delivered Page with Kimi WebBridge

**Files:**
- Verify: `index.html`
- Verify: `styles.css`
- Inspect: desktop and mobile screenshots returned by Kimi WebBridge

**Interfaces:**
- Consumes: completed Tasks 1 and 2 served at `http://127.0.0.1:8766/index.html`.
- Produces: observed layout assertions, two inspected screenshots, working modal/navigation/slider checks, a checked external paper link, and an empty runtime-error list.

- [ ] **Step 1: Start the local site and connect Kimi WebBridge**

Run the server as a background task from the repository root:

```bash
python -m http.server 8766
```

Expected: the server listens on port 8766 and `http://127.0.0.1:8766/index.html` returns the page.

Check WebBridge:

```bash
curl.exe -s http://127.0.0.1:10086/status
```

If the connection is refused, run `"$USERPROFILE/.kimi-webbridge/bin/kimi-webbridge.exe" start` and check the printed address. Use `new_session` from the status response for every command; if it is absent, use the fresh session ID `agent-homepage-refinement-20261222`.

- [ ] **Step 2: Open the local page and audit the desktop DOM**

When using the fallback session, write this JSON to `.webbridge-navigate.json`; if the status response supplied `new_session`, use that returned string as the `session` value:

```json
{"action":"navigate","args":{"url":"http://127.0.0.1:8766/index.html","newTab":true,"group_title":"主页优化验证"},"session":"agent-homepage-refinement-20261222"}
```

Send it with the exact command below, then remove `.webbridge-navigate.json`. Use a different uniquely named request file for each later WebBridge command.

```bash
curl.exe -s -X POST http://127.0.0.1:10086/command -H "Content-Type: application/json" --data-binary @.webbridge-navigate.json
```

Wait for `.publication`, take an ARIA snapshot, and run:

```javascript
(() => ({
  title: document.title,
  publications: document.querySelectorAll('.publication').length,
  summaries: document.querySelectorAll('.pub-summary').length,
  abstractControls: document.querySelectorAll('.toggle-abstract, .abstract').length,
  horizontalOverflow: document.documentElement.scrollWidth > window.innerWidth,
  missingImages: [...document.images].filter(img => !img.complete || img.naturalWidth === 0).map(img => img.src)
}))()
```

Save the following complete payload as `.webbridge-desktop-audit.json` and send it with the same `curl.exe` request pattern:

```json
{"action":"evaluate","args":{"code":"(() => ({title: document.title, publications: document.querySelectorAll('.publication').length, summaries: document.querySelectorAll('.pub-summary').length, abstractControls: document.querySelectorAll('.toggle-abstract, .abstract').length, horizontalOverflow: document.documentElement.scrollWidth > window.innerWidth, missingImages: [...document.images].filter(img => !img.complete || img.naturalWidth === 0).map(img => img.src)}))()"},"session":"agent-homepage-refinement-20261222"}
```

Expected values: title `Lin Chen`, 18 publications, 18 summaries, 0 abstract controls, `horizontalOverflow:false`, and no missing images.

Capture a desktop PNG screenshot without an explicit path, then open the returned path with the image viewer and inspect the header, publication rows, badges, project media, and footer.

- [ ] **Step 3: Exercise navigation, modal, and comparison slider**

Click `a[href="#publications"]` using the observed element reference. Verify with:

```javascript
(() => ({hash: location.hash, sectionTop: Math.round(document.querySelector('#publications').getBoundingClientRect().top)}))()
```

Expected: `hash:"#publications"` and the section near the sticky navigation.

Click the first `.pub-image img`, then verify:

```javascript
(() => ({display: getComputedStyle(document.querySelector('#imageModal')).display, bodyOverflow: document.body.style.overflow, caption: document.querySelector('#caption').textContent}))()
```

Expected: `display:"flex"`, `bodyOverflow:"hidden"`, and caption `LargeGS`. Send `Escape` and verify that the modal is hidden and body scrolling is restored.

Set and dispatch the existing slider input through `evaluate`:

```javascript
(() => {
  const slider = document.querySelector('#sibitu-slider');
  slider.value = 72;
  slider.dispatchEvent(new Event('input', {bubbles: true}));
  return {
    clipPath: document.querySelector('.foreground-img').style.clipPath,
    buttonLeft: document.querySelector('.slider-button').style.left
  };
})()
```

Expected: `clipPath:"inset(0 28% 0 0)"` and `buttonLeft:"calc(72% - 12px)"`.

- [ ] **Step 4: Verify mobile rendering and capture a screenshot**

Use WebBridge `cdp` with method `Emulation.setDeviceMetricsOverride` and these exact params:

```json
{"width":390,"height":844,"deviceScaleFactor":1,"mobile":true}
```

Run:

```javascript
(() => ({
  viewport: window.innerWidth,
  documentWidth: document.documentElement.scrollWidth,
  horizontalOverflow: document.documentElement.scrollWidth > window.innerWidth,
  publicationDirection: getComputedStyle(document.querySelector('.publication')).flexDirection,
  projectColumns: getComputedStyle(document.querySelector('.project-item')).gridTemplateColumns
}))()
```

Expected: viewport 390, no horizontal overflow, `publicationDirection:"column"`, and one project grid column. Capture a mobile PNG screenshot, open the returned path with the image viewer, and inspect all sections for clipping, overlap, tiny badges, and unintended wrapping.

Restore desktop metrics with `Emulation.clearDeviceMetricsOverride` and an empty params object.

- [ ] **Step 5: Check paper links and runtime errors**

Verify that every publication contains at least one external link and that LargeGS points to the requested arXiv paper:

```javascript
(() => {
  const publications = [...document.querySelectorAll('.publication')];
  return {
    entriesWithoutLinks: publications.filter(pub => !pub.querySelector('.title-links a[href^="http"]')).length,
    largeGSHref: publications[0].querySelector('.title-links a').href,
    externalTargets: publications.flatMap(pub => [...pub.querySelectorAll('.title-links a')].map(a => a.href))
  };
})()
```

Expected: `entriesWithoutLinks:1` (CODE has no external link in the source page), `largeGSHref:"https://arxiv.org/abs/2612.23870"`, and the preserved external-link list. Open the LargeGS URL in a new WebBridge tab, wait for `LargeGS`, and confirm the arXiv abstract page loads; then return to the local tab.

Enable `Runtime` and `Log` through CDP, add this error collector with `Page.addScriptToEvaluateOnNewDocument`, and reload the local page:

```javascript
window.__homepageErrors = [];
window.addEventListener('error', event => window.__homepageErrors.push(event.message));
window.addEventListener('unhandledrejection', event => window.__homepageErrors.push(String(event.reason)));
```

After `.publication` is present, evaluate `window.__homepageErrors`. Expected: `[]`. Check the WebBridge network list for the local HTML, CSS, and image requests; expected: no failed local requests.

- [ ] **Step 6: Clean up and inspect the final working tree**

Close the original WebBridge session once with `close_session` when lifecycle cleanup is supported, then stop the temporary HTTP server. Remove all temporary WebBridge request JSON files.

Run:

```bash
git status --short
```

Expected: only `index.html`, `styles.css`, and the approved design/plan documents are modified; no screenshots, logs, request files, or test artifacts remain in the repository.
