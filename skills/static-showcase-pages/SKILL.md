---
name: static-showcase-pages
description: "演示型纯前端静态页面开发Skill。Use when an AI coding agent needs to create or improve presentation-style static websites that can replace PPT decks: standalone HTML/CSS/JS slide pages, explainer microsites, visual narratives, static diagrams, course/share pages, or browser-viewable demos with strong planning, pagination structure, responsive layout, interactivity, and browser verification."
---

# 演示型纯前端静态页面开发Skill

## Goal

Create static presentation websites that feel intentionally designed, load directly in a browser, and can stand in for a PPT when the user wants a polished, shareable, interactive webpage. Favor clear pagination, strong information hierarchy, responsive composition, and browser verification over decorative complexity.

When this skill starts, introduce it briefly in user-facing language:

> 我是一个做演示型网站的 Skill，适合把 PPT、课程、产品介绍、方法论、案例复盘做成可翻页、可展示、可分享的静态网页。

## Workflow

Follow this order. Do not start implementation until the page structure and visual direction are clear enough to avoid large rework.

1. Introduce the skill and clarify the job: PPT replacement, course/share page, product explanation, method framework, case review, visual report, or mixed format.
2. Ask the key planning questions before development unless the user has already answered them:
   - 你想做一个什么主题的演示网站？
   - 有没有已经定好的内容分页框架？
   - 这次更像课程讲解、产品发布、方案汇报，还是作品展示？
   - 有没有配色、字体、参考图或品牌风格要求？
3. Draft the pagination framework first. Include page number, page role, core message, main visual module, and required interactions.
4. Confirm or refine the visual direction: palette, typography mood, background, density, layout rhythm, and interaction style.
5. Only after the above is settled, build the page. Use one self-contained HTML file by default unless the existing project already has a framework.
6. Use semantic HTML, CSS variables, and minimal JavaScript. Avoid external dependencies unless the user requests them or the repo already uses them.
7. Verify in the browser, not just by reading code. Check rendering, navigation, console errors, viewport fit, content overlap, and click behavior.

## Pagination Planning

For slide-like presentation websites, define the exact pages before coding. A good default structure is:

```md
P1 封面：主题、署名、日期
P2 背景 / 目标 / 总结：本网页分享的主要内容是什么
P3 目录：可选；适合内容较长或章节较多时使用
P4 章节 A：第一个核心内容模块
P5 章节 B：第二个核心内容模块
P6 章节 C：第三个核心内容模块
P7 总结页：关键结论、下一步行动、资料入口
```

If the content is short, skip the directory page. If the content is long, expand chapters into more pages, but confirm the framework before implementation.

Each planned page should include:

- Page title and one-sentence message.
- Main visual structure: cards, timeline, diagram, comparison, table, directory tree, code panel, media, or callout.
- Interaction requirements: pagination, blank-click navigation, copy buttons, local scrolling, tabs, expandable sections, or diagram states.
- Risk notes: long text, dense diagrams, tall viewport pressure, mobile stacking, or likely overflow.

## Visual Direction

- Make the page feel designed, not generated: choose a clear visual system, deliberate spacing, and a restrained palette.
- Prefer big visual structures with smaller supporting text. Avoid filling the screen with large paragraphs.
- Put titles where presentation users expect them: usually top-left, with the visual body below or to the right.
- Keep hero emphasis lines short and intentional. If a phrase is meant to read as one punchline, constrain its card width and use `white-space: nowrap` only when verified that it does not overflow at target viewports.
- Avoid a single large decorative container around all content unless it is required by the design. Large fixed panels often create poor responsiveness.
- Use cards, chips, timelines, diagrams, and scrollable subcomponents as local structure, not as one global frame.
- Group related labels, titles, and content cards inside the same larger module panel when they are conceptually one unit. Avoid leaving a module title floating far away from the cards it explains.
- Prefer native HTML/CSS diagrams for critical presentation visuals. If an external diagram library is used, verify the rendered output in-browser and provide a local fallback so the slide never appears blank.
- Keep the background simple but alive: subtle grid, soft gradients, or quiet texture are usually enough.
- For module-heavy pages, wrap each conceptual group in its own module area so labels, titles, and cards read as one unit.
- Do not add visible instructions explaining the UI unless the presentation itself needs them. Controls should be understandable through placement and affordance.

## Responsive Layout Rules

- Design for both width and height. Presentation pages often fail on short laptop screens, not only on narrow mobile screens.
- Avoid fixed slide dimensions such as `width: 1180px; height: 680px` for primary content. Use fluid containers, `minmax(0, 1fr)`, `clamp()`, and sensible max widths.
- Do not center all content inside a narrow stage on wide screens. Let content use the available width while preserving readable line lengths.
- Reserve a footer or navigation safety area so content does not collide with pagination, buttons, or keyboard hints.
- Treat empty space as part of the composition. Do not stretch cards just to fill a row; shorten emphasis cards when the surrounding whitespace makes the page feel more premium.
- Add low-height breakpoints, for example `@media (max-height: 760px) and (min-width: 901px)`, to reduce title size, card padding, and gaps.
- If a large directory, code sample, table, or long list is required, put that element in its own scrollable component. Avoid making the entire slide scroll unless the page is article-like.
- On mobile, stack columns, remove unnecessary presentation chrome, and let the document scroll normally.
- Do not scale font size directly with viewport width. Use sensible fixed or `clamp()` ranges and verify the longest Chinese and English strings.

## Slide And Pagination Rules

For static slide-like pages:

- Keep exactly one active slide visible.
- Do not rely on `opacity: 0` alone for inactive slides. Animations can accidentally reveal hidden pages.
- Hide inactive slides with `display: none` or a strong combination of `visibility: hidden`, `pointer-events: none`, `aria-hidden="true"`, and `inert`.
- After changing pages, verify only one slide is visible in computed styles.
- Support keyboard navigation when useful: ArrowLeft, ArrowRight, Space, Home, End.
- Support click-on-blank navigation for presentation pages when it will not conflict with interactive elements. Only advance when the click target is the slide/deck background itself; never advance when clicking text, headings, cards, colored blocks, buttons, links, scrollable panels, diagrams, forms, or content modules.
- Keep controls lightweight. Prefer page dots and a keyboard hint over large buttons unless the user specifically wants buttons.
- The footer/pagination area is not a content area. Reserve enough space so it never overlaps slide content.

Safe inactive-slide pattern:

```css
.slide {
  display: none;
}

.slide.active {
  display: block;
}
```

If animated transitions are required, ensure the inactive state cannot be reanimated into visibility:

```css
.slide {
  opacity: 0;
  visibility: hidden;
  pointer-events: none;
}

.slide.active {
  opacity: 1;
  visibility: visible;
  pointer-events: auto;
}

.slide[aria-hidden="true"] {
  display: none;
}
```

## Adaptive Component Patterns

- Use grids with flexible tracks: `grid-template-columns: minmax(0, .8fr) minmax(0, 1.2fr)`.
- Use `clamp()` for typography and spacing, but keep upper bounds conservative for presentation pages.
- Use `max-height` plus `overflow: auto` for local scroll areas such as code, directory trees, or data tables.
- For dense pages, hide secondary explanatory copy at low heights before shrinking the main message too far.
- Use `box-sizing: border-box` globally.
- Avoid nested scroll traps. There should usually be at most one intentionally scrollable area inside a slide.
- For scrollable components, add a subtle affordance such as a fade or hint, and hide it once the user scrolls.

## Verification Checklist

Run a local static server when possible:

```bash
python3 -m http.server 8126
```

Then verify with a browser automation tool or manual browser checks:

- Page loads and body has meaningful text.
- No console errors or framework overlays.
- Critical diagrams render meaningful visible content; do not accept a blank panel caused by a failed external library or CDN import.
- Every slide or section renders the expected title.
- Exactly one slide is visible after each pagination action.
- Default laptop viewport works, especially around `1280x633` or similarly short heights.
- Wider desktop view does not trap content in an overly narrow center column.
- Mobile width stacks content and remains readable.
- Content does not collide with footer navigation.
- Single-line hero or callout phrases do not wrap unexpectedly and do not overflow their card.
- No regular text element has `scrollWidth > clientWidth`; run a browser-side overflow scan after layout changes.
- Intended local scroll components scroll internally, while the slide itself does not scroll unless intentionally article-like.
- Download links or local assets return `200 OK` when served statically.

Useful visibility test for slide decks:

```js
(() => {
  const slides = [...document.querySelectorAll(".slide")];
  return slides.filter((slide) => {
    const style = getComputedStyle(slide);
    return style.display !== "none" &&
      style.visibility !== "hidden" &&
      Number(style.opacity) > 0.99;
  }).length;
})()
```

Useful text-overflow test for each active slide:

```js
(() => {
  const allowed = ".scroll-area, .code-panel, .diagram-panel, pre, svg";
  const active = document.querySelector(".slide.active");
  return [...active.querySelectorAll("h1,h2,h3,p,span,div,li,strong,code,a,button")]
    .filter((el) => !el.closest(allowed))
    .filter((el) => {
      const style = getComputedStyle(el);
      const text = el.textContent.trim();
      if (!text || style.display === "none" || style.visibility === "hidden") return false;
      const horizontal = el.scrollWidth > el.clientWidth + 3;
      const clippedVertical =
        (style.overflow === "hidden" || style.overflowY === "hidden") &&
        el.scrollHeight > el.clientHeight + 8;
      return horizontal || clippedVertical;
    })
    .map((el) => ({
      tag: el.tagName,
      className: el.className,
      text: el.textContent.trim().slice(0, 80),
      scrollWidth: el.scrollWidth,
      clientWidth: el.clientWidth,
      scrollHeight: el.scrollHeight,
      clientHeight: el.clientHeight
    }));
})()
```

## Common Failure Modes

- A transparent inactive page remains underneath the active page and becomes visible during animation.
- A large fixed background panel causes huge side gutters or content clipping on wide and short screens.
- The page only responds to width breakpoints and fails on low-height laptop windows.
- Long code or directory content makes the whole slide scroll instead of a dedicated inner component.
- Title type is too large, leaving no room for the visual body.
- Footer controls overlap content because no safety padding was reserved.
- Browser verification is skipped because the file "looks fine" from code inspection.
