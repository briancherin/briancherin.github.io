---
{"dg-publish":true,"dgShowToc":false,"permalink":"/creations/comic/infinite-self/","dgPassFrontmatter":true}
---

A little comic strip I made back in 2020.

<style>
.comic-carousel {
  display: flex;
  gap: 18px;
  overflow-x: auto;
  overscroll-behavior-x: contain;
  scroll-snap-type: x mandatory;
  scroll-behavior: smooth;
  margin: 1rem calc(50% - 50vw) 0;
  padding: 0 max(12px, calc((100vw - 860px) / 2)) 14px;
  scrollbar-width: thin;
}
.comic-carousel figure {
  flex: 0 0 min(100%, 860px);
  scroll-snap-align: center;
  scroll-margin-top: calc(6rem + env(safe-area-inset-top));
  margin: 0;
}
#infinite-self p {
  margin: 0;
  overflow: hidden;
  background: #f7f3ea;
  border: 1px solid rgba(0, 0, 0, 0.14);
  border-radius: 6px;
}
#infinite-self img {
  display: block;
  width: 100%;
  aspect-ratio: 4 / 5;
  max-height: 78vh;
  object-fit: contain;
}
/* Balance the uneven light on the paper while keeping the pencil marks intact. */
#infinite-self img,
#infinite-self-page img {
  filter: saturate(0.55) contrast(1.35) brightness(1.72);
}
#infinite-self #comic-panel-01 img,
#infinite-self #comic-panel-02 img {
  filter: saturate(0.4) contrast(2.15) brightness(1.56);
}
#infinite-self #comic-panel-03 img,
#infinite-self #comic-panel-05 img,
#infinite-self #comic-panel-06 img {
  filter: saturate(0.5) contrast(1.6) brightness(1.63);
}
#infinite-self #comic-panel-04 img,
#infinite-self #comic-panel-08 img,
#infinite-self #comic-panel-11 img {
  filter: saturate(0.55) contrast(1.32) brightness(1.83);
}
#infinite-self #comic-panel-12 img {
  filter: saturate(0.6) contrast(1.13) brightness(1.89);
}
.comic-carousel figcaption {
  margin-top: 8px;
  text-align: center;
  color: var(--text-muted);
  font-size: 0.9rem;
}
.comic-panel-controls {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.75rem;
}
.comic-panel-controls a,
.comic-panel-controls span {
  min-width: 2.25rem;
  min-height: 2rem;
  display: inline-grid;
  place-items: center;
  border: 1px solid var(--background-modifier-border);
  border-radius: 999px;
  text-decoration: none;
}
.comic-panel-controls .comic-panel-count {
  min-width: 4.5rem;
  border: 0;
}
.comic-panel-controls .is-disabled {
  opacity: 0.35;
}
.comic-panel-nav {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 0.45rem;
  margin: 0.75rem 0 1.6rem;
}
.comic-panel-nav a {
  min-width: 2rem;
  min-height: 2rem;
  display: inline-grid;
  place-items: center;
  border: 1px solid var(--background-modifier-border);
  border-radius: 999px;
  text-decoration: none;
}
.comic-full-page img {
  display: block;
  width: 100%;
  max-width: 1100px;
  margin: 1rem auto;
  background: #f7f3ea;
  border: 1px solid rgba(0, 0, 0, 0.14);
  border-radius: 6px;
}
</style>

<div class="comic-carousel" id="infinite-self" aria-label="Infinite Self comic carousel" style="display: flex; gap: 18px; overflow-x: auto; overscroll-behavior-x: contain; scroll-snap-type: x mandatory; scroll-behavior: smooth; margin: 1rem calc(50% - 50vw) 0; padding: 0 max(12px, calc((100vw - 860px) / 2)) 14px; scrollbar-width: thin;">

<figure id="comic-panel-01" style="flex: 0 0 min(100%, 860px); scroll-snap-align: center; margin: 0;">

![Infinite Self comic panel 1 — A short-haired person faces forward, both eyes shaded in pencil.](/img/user/Creations/Comic/Assets/Infinite%20Self/panel-01.jpg)

<figcaption class="comic-panel-controls"><span class="is-disabled" aria-hidden="true">&larr;</span><span class="comic-panel-count">1 / 12</span><a href="#comic-panel-02" aria-label="Next panel" title="Next panel">&rarr;</a></figcaption>
</figure>

<figure id="comic-panel-02" style="flex: 0 0 min(100%, 860px); scroll-snap-align: center; margin: 0;">

![Infinite Self comic panel 2 — The view closes in on one wide-open eye.](/img/user/Creations/Comic/Assets/Infinite%20Self/panel-02.jpg)

<figcaption class="comic-panel-controls"><a href="#comic-panel-01" aria-label="Previous panel" title="Previous panel">&larr;</a><span class="comic-panel-count">2 / 12</span><a href="#comic-panel-03" aria-label="Next panel" title="Next panel">&rarr;</a></figcaption>
</figure>

<figure id="comic-panel-03" style="flex: 0 0 min(100%, 860px); scroll-snap-align: center; margin: 0;">

![Infinite Self comic panel 3 — The eye fills the frame. A fleck of light shines in the pupil.](/img/user/Creations/Comic/Assets/Infinite%20Self/panel-03.jpg)

<figcaption class="comic-panel-controls"><a href="#comic-panel-02" aria-label="Previous panel" title="Previous panel">&larr;</a><span class="comic-panel-count">3 / 12</span><a href="#comic-panel-04" aria-label="Next panel" title="Next panel">&rarr;</a></figcaption>
</figure>

<figure id="comic-panel-04" style="flex: 0 0 min(100%, 860px); scroll-snap-align: center; margin: 0;">

![Infinite Self comic panel 4 — A close-up of the iris shows irregular shapes around the dark pupil.](/img/user/Creations/Comic/Assets/Infinite%20Self/panel-04.jpg)

<figcaption class="comic-panel-controls"><a href="#comic-panel-03" aria-label="Previous panel" title="Previous panel">&larr;</a><span class="comic-panel-count">4 / 12</span><a href="#comic-panel-05" aria-label="Next panel" title="Next panel">&rarr;</a></figcaption>
</figure>

<figure id="comic-panel-05" style="flex: 0 0 min(100%, 860px); scroll-snap-align: center; margin: 0;">

![Infinite Self comic panel 5 — Only the curved edge of the pupil remains on the right.](/img/user/Creations/Comic/Assets/Infinite%20Self/panel-05.jpg)

<figcaption class="comic-panel-controls"><a href="#comic-panel-04" aria-label="Previous panel" title="Previous panel">&larr;</a><span class="comic-panel-count">5 / 12</span><a href="#comic-panel-06" aria-label="Next panel" title="Next panel">&rarr;</a></figcaption>
</figure>

<figure id="comic-panel-06" style="flex: 0 0 min(100%, 860px); scroll-snap-align: center; margin: 0;">

![Infinite Self comic panel 6 — Angular fragments float beside a dark, jagged mass.](/img/user/Creations/Comic/Assets/Infinite%20Self/panel-06.jpg)

<figcaption class="comic-panel-controls"><a href="#comic-panel-05" aria-label="Previous panel" title="Previous panel">&larr;</a><span class="comic-panel-count">6 / 12</span><a href="#comic-panel-07" aria-label="Next panel" title="Next panel">&rarr;</a></figcaption>
</figure>

<figure id="comic-panel-07" style="flex: 0 0 min(100%, 860px); scroll-snap-align: center; margin: 0;">

![Infinite Self comic panel 7 — Beneath the floating fragments, a figure raises both arms over its head.](/img/user/Creations/Comic/Assets/Infinite%20Self/panel-07.jpg)

<figcaption class="comic-panel-controls"><a href="#comic-panel-06" aria-label="Previous panel" title="Previous panel">&larr;</a><span class="comic-panel-count">7 / 12</span><a href="#comic-panel-08" aria-label="Next panel" title="Next panel">&rarr;</a></figcaption>
</figure>

<figure id="comic-panel-08" style="flex: 0 0 min(100%, 860px); scroll-snap-align: center; margin: 0;">

![Infinite Self comic panel 8 — Seen from the side, the silhouette reaches up with both arms.](/img/user/Creations/Comic/Assets/Infinite%20Self/panel-08.jpg)

<figcaption class="comic-panel-controls"><a href="#comic-panel-07" aria-label="Previous panel" title="Previous panel">&larr;</a><span class="comic-panel-count">8 / 12</span><a href="#comic-panel-09" aria-label="Next panel" title="Next panel">&rarr;</a></figcaption>
</figure>

<figure id="comic-panel-09" style="flex: 0 0 min(100%, 860px); scroll-snap-align: center; margin: 0;">

![Infinite Self comic panel 9 — The figure sits with arms spread on a curved surface. The handwritten date reads 9/5/2020.](/img/user/Creations/Comic/Assets/Infinite%20Self/panel-09.jpg)

<figcaption class="comic-panel-controls"><a href="#comic-panel-08" aria-label="Previous panel" title="Previous panel">&larr;</a><span class="comic-panel-count">9 / 12</span><a href="#comic-panel-10" aria-label="Next panel" title="Next panel">&rarr;</a></figcaption>
</figure>

<figure id="comic-panel-10" style="flex: 0 0 min(100%, 860px); scroll-snap-align: center; margin: 0;">

![Infinite Self comic panel 10 — From farther away, the figure sits cross-legged in the middle of an oval.](/img/user/Creations/Comic/Assets/Infinite%20Self/panel-10.jpg)

<figcaption class="comic-panel-controls"><a href="#comic-panel-09" aria-label="Previous panel" title="Previous panel">&larr;</a><span class="comic-panel-count">10 / 12</span><a href="#comic-panel-11" aria-label="Next panel" title="Next panel">&rarr;</a></figcaption>
</figure>

<figure id="comic-panel-11" style="flex: 0 0 min(100%, 860px); scroll-snap-align: center; margin: 0;">

![Infinite Self comic panel 11 — The oval takes the shape of an eye, with the seated figure at its center.](/img/user/Creations/Comic/Assets/Infinite%20Self/panel-11.jpg)

<figcaption class="comic-panel-controls"><a href="#comic-panel-10" aria-label="Previous panel" title="Previous panel">&larr;</a><span class="comic-panel-count">11 / 12</span><a href="#comic-panel-12" aria-label="Next panel" title="Next panel">&rarr;</a></figcaption>
</figure>

<figure id="comic-panel-12" style="flex: 0 0 min(100%, 860px); scroll-snap-align: center; margin: 0;">

![Infinite Self comic panel 12 — The figure curls into the dark pupil of the eye.](/img/user/Creations/Comic/Assets/Infinite%20Self/panel-12.jpg)

<figcaption class="comic-panel-controls"><a href="#comic-panel-11" aria-label="Previous panel" title="Previous panel">&larr;</a><span class="comic-panel-count">12 / 12</span><span class="is-disabled" aria-hidden="true">&rarr;</span></figcaption>
</figure>

</div>

<nav class="comic-panel-nav" aria-label="Comic panel navigation">
  <a href="#comic-panel-01" aria-label="Go to panel 1">1</a>
  <a href="#comic-panel-02" aria-label="Go to panel 2">2</a>
  <a href="#comic-panel-03" aria-label="Go to panel 3">3</a>
  <a href="#comic-panel-04" aria-label="Go to panel 4">4</a>
  <a href="#comic-panel-05" aria-label="Go to panel 5">5</a>
  <a href="#comic-panel-06" aria-label="Go to panel 6">6</a>
  <a href="#comic-panel-07" aria-label="Go to panel 7">7</a>
  <a href="#comic-panel-08" aria-label="Go to panel 8">8</a>
  <a href="#comic-panel-09" aria-label="Go to panel 9">9</a>
  <a href="#comic-panel-10" aria-label="Go to panel 10">10</a>
  <a href="#comic-panel-11" aria-label="Go to panel 11">11</a>
  <a href="#comic-panel-12" aria-label="Go to panel 12">12</a>
</nav>

<details class="comic-full-page" id="infinite-self-page">
<summary>Full-page view</summary>

![Full page of Infinite Self](/img/user/Creations/Comic/Assets/Infinite%20Self/full-sheet.jpg)

</details>
