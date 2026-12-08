---
title: "Use CSS to enforce the use of the <code>lang</code> attribute"
author: "Eric W. Bailey"
author_bio: "Eric is an accessibility advocate, designer, writer, developer, and speaker."
date: 2026-12-23
author_links:
  - label: "Website/Blog"
    url: "https://ericwbailey.website/"
    link_label: "ericwbailey.website"
image: "advent26_23"
active: false
---
It is 2026 and many web experiences are still missing the `lang` attribute. 

You don’t have to take my word for it, either. It is [one of the biggest categories of programatically detectable accessibility issues](https://webaim.org/projects/million/#languages:~:text=Missing%20document%20language), according to WebAIM’s Millions report. The 2025 edition of the Web Almanac also [cites that ~15% of all sites are also missing it](https://almanac.httparchive.org/en/2025/accessibility#language-identification:~:text=In%202025%2C%20roughly%2086%25%20of%20sites%20include%20a%20valid%20lang%20attribute).

This stinks, because adding this little attribute and the relevant value has a great impact: 


- Helps to programatically set the language of an entire experience, for better browser translation efforts,
- Instructs screen readers how to pronounce content,
- Helps inform OS spellchecking,
- Creates better browser automatic hyphenation results,
- Guides the browser to generate accurate quotation marks and ligatures,
- Helps with font and glyph selection for Han characters shared across Chinese, Japanese, and Korean,
- Helps make localization-specific layout tweaks expected by language communities when used as a parent CSS selector,
- etc.
## No business case

A friend of mine once told me that the project manager at their job won’t allow them to add a missing `lang` attribute to their site’s template following an accessibility audit. They said it has no apparent value to the business. Unfortunately, I feel this kind of thinking is widespread today.

Nine characters that would fix the entire problem if declared on the `html` element of the site’s overall page template, perpetually banished to the backlog. So, what can we do about it?

## Punch back

Subtlety is wasted on the unsubtle. Add this CSS to your reset or normalization stylesheet. Liking CSS these days is in the minority, so nobody is checking it:

```css
:where(
  [missing-a-lang-attribute],
  html:not([lang])
) {
  pointer-events: none;

  &::before {
    background-color: #000;
    color: #fff;
    content: "Missing a lang attribute and value on the HTML element";
    display: block;
    font-family: sans-serif;
    position: fixed;
      top: 0;
      left: 0;
    height: 100svh;
    width: 100svw;
  }
}
```

This is what it does if the `lang` attribute is missing on the `html` element:

<p class="codepen" data-height="300" data-pen-title="lang attribute linting" data-version="2" data-default-tab="result" data-slug-hash="emWboZL" data-user="ericwbailey" style="height: 300px; box-sizing: border-box; display: flex; align-items: center; justify-content: center; border: 2px solid; margin: 1em 0; padding: 1em;">
  <span>See the Pen <a href="https://codepen.io/editor/ericwbailey/pen/01a2321c-cb98-7f0a-bfa0-8152422c44a2">
  lang attribute linting</a> by Eric Bailey (<a href="https://codepen.io/ericwbailey">@ericwbailey</a>)
  on <a href="https://codepen.io">CodePen</a>.</span>
</p>

Of note here:

- `:where()` allows us to use a companion data attribute selector to show a human-friendly error message in the dev tool inspector.
- We block everything, but also take the nuclear option and prevent anyone from clicking anything.

Maybe that project manager can be motivated by fear. If you’re feeling particularly devious, you can alter the `content` string to make it sound a lot scarier 😈 


<p class="codepen" data-height="300" data-pen-title="lang attribute linting, spicy edition" data-version="2" data-default-tab="result" data-slug-hash="XJRGzpN" data-user="ericwbailey" style="height: 300px; box-sizing: border-box; display: flex; align-items: center; justify-content: center; border: 2px solid; margin: 1em 0; padding: 1em;">
  <span>See the Pen <a href="https://codepen.io/editor/ericwbailey/pen/01a2519c-c559-7d59-a2cf-7946352e325d">
  lang attribute linting, spicy edition</a> by Eric Bailey (<a href="https://codepen.io/ericwbailey">@ericwbailey</a>)
  on <a href="https://codepen.io">CodePen</a>.</span>
</p>

## Wrapping up

Yes, I am aware that this is CSS trickery on a blog called HTMHell. But I am all for it if some CSS devilry helps raise the bar for HTML.

<script async src="https://public.codepenassets.com/embed/index.js"></script>
