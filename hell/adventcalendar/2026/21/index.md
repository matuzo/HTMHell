---
title: "The unreasonable usefulness of document.currentScript"
author: "Peter Kröner"
author_bio: "Webdev trash panda, coding druid, developer relations engineer."
date: 2026-12-21
author_links:
  - label: "Website"
    url: "https://www.peterkroener.de/"
    link_label: "peterkroener.de"
  - label: "Mastodon"
    url: "https://mastodon.social/@sir_pepe"
    link_label: "@sir_pepe"
  - label: "Bluesky"
    url: "https://bsky.app/profile/sirpepe.bsky.social"
    link_label: "@sirpepe.bsky.social"
  - label: "LinkedIn"
    url: "https://www.linkedin.com/in/peterkroener/"
    link_label: "/in/peterkroener"
intro: "<p>A not-at-all-short primer on how to use some of the worst features of HTML to your advantage.</p>"
image: "advent26_21"
active: false
---
Web developers like to attack every problem with only the most powerful tool available. Left to their own devices, they'll sail to the grocery store in Ford-class aircraft carriers, and they would consider commuting to work in Saturn V moon rockets, if only hydrazine prices came down a little. But as reasonable professionals, they of course mitigate the impacts of their choices! Acknowledging that big tools are bigly complicated, today's developers offload the ever-more disorienting task of actually _building_ the usual amalgamations of React and TailwindCSS onto their AI boyfriends. This is, we are told, the way of the future.

But there does exist another way: a way to build dazzling hypertext experiences while not only leaving the oceans unboiled but also circumventing all frontend framework frivolities. This is, of course, the primordial path, on which technological troglodytes knuckle-drag their way towards HTML-first, lightning-fast, and dependency-free islands of sorta-reactivity. And it all starts by going back to the 1990s.

## You're holding script wrong

When Brendan Eich came up with JavaScript, he was forced to split his attention between building his new programming language and hating the gays. The implementation of a proper DOM API thus fell by the wayside, and we were left with `document.write()` instead:

```html
<p>
  Hello
  <script>
    document.write("<b>World</b>");
  </script>
</p>

<!--
  End result:
  <p>
    Hello <b>World</b>
  </p>
-->
```

The HTML specifications [generously describe](<https://html.spec.whatwg.org/#document.write()>) `document.write()` and `document.writeln()` as having “very idiosyncratic behavior.” This largely comes down to the fact that both functions directly interact with the HTML parser as it is digesting the document containing the script. Every string fed into `document.write()` ends up as just another token in the HTML parser stream, with the idea being to construct entire web documents from JS as they load. In the paleoarchean period, when framesets ruled supreme, this was not the worst idea: store an application state object somewhere in the parent document and construct the frames client-side by passing state-dependent strings to `document.write()`. And thus the single-page application was born—built from `print()` equivalents and framesets, but perfectly functional.

There is a cost to the quaint elegance in this pattern: to make it work, _every_ `<script>` has to interrupt the HTML parser. Since the browser can't _know_ that there is (presumably) no `document.write("<!--")` hiding in the latest React runtime, it has to treat every script with suspicion, letting it run to completion before attempting the next. Consequently, speed freaks identify unadorned script tags in a document's `<head>` as a performance antipattern. The so-called “performance experts” instead advocate adding the `defer` attribute to scripts, making them run only once the document is fully parsed. Some even propagandize the use of `type="module"`, which not only unblocks the HTML parser but also runs JavaScript in a somewhat less flavorful mode.

To all this I say, “That's not _entirely_ wrong!” But learning from history includes taking what works and keeping on applying it to new scenarios. The old parser-pausing scripts can serve us well, even in 2026 and beyond. If you slap `type="module"` onto every `<script>` in your code base, then it's entirely possible that you're holding it wrong and leaving a lot on the table.

## Remember that you're here forever

Browsers, like CSS files in enterprise projects, are append-only. New standards and features can be added, but backwards compatibility is a top priority. Every web engine's primary objective is to display web pages, and the sum of all web pages contains multitudes—from brand-spanking achievements in slop channeling to extremely Web 1.0 gif graveyards. And all of that _has_ to work in a modern browser, for which it has to support _every_ feature and API that ever existed. This is illustrated by the fact that one can still use arbitrary strings in `bgcolor` attributes to conjure up colors:

```html
<body bgcolor="chucknorris"></body>
```

Passing the name of yet another homophobic hackjob into the `bgcolor` html attribute famously results in a red background. This is due to the HTML standard not only requiring browsers to still support `bgcolor` (on `<table>` and `<body>`) but also specifying adherence to the [legacy color value algorithm](https://html.spec.whatwg.org/#colours). This unexploded ordnance from the first browser war turns `chucknorris` into `#C00000` which, while not immediately useful, illustrates how browser features never really go away—and this includes the good/bad old parser-blocking vanilla `<script>` element. We can still stop the HTML parser dead in its tracks, which is occasionally (very occasionally) just what we need.

Non-module scripts in 2026 tap into the same source of power as they did in the 1990s. They interrupt the HTML parser and thus allow pre-`DOMContentLoaded` DOM manipulation on the fly. The truly deranged/dedicated may opt into also resurrecting `document.write()`, but this is not at all required; we can use today's DOM APIs in yesterday's scripts no problem, all thanks to `document.currentScript`. When a browser is processing a non-module script, `document.currentScript` points to the `<script>` element that hosts the relevant piece of code. At all other times, `document.currentScript` is `null`. As such, `document.currentScript` serves as the entry point into DOM operations without resorting to the barbarisms of `document.write()`, opening up quite a few use cases.

## Use case 1: reusable, replicable non-components (jQuery plugin 2.0)

Suppose a web project needs an extremely one-off frontend feature: something like randomly selecting one of four images to be displayed:

```html
<figure class="show-only-one-of-the-below-images">
  <img src="a.avif" alt="" />
  <img src="b.avif" alt="" />
  <img src="c.avif" alt="" />
  <img src="d.avif" alt="" />
</figure>
```

If it is built with any of the usual frameworks, it will probably end up getting implemented as some kind of component—therefore reusable and easy to build thanks to ergonomic framework APIs. But how do we tackle this outside the SPA behemoths, in projects where HTML is front and center?

In a time before time, this kind of job would have been the purview of some sort of jQuery incantation. Either as a plugin or an ad-hoc script, _somebody_ would put some code _somewhere_, hoping that no other part of the project squats the `show-only-one-of-the-below-images` class name and manipulating (or generating) the required DOM structure to taste. The downsides of this approach are legion: displaced spaghetti code, zero encapsulation, and the distinct odor of the dark ages, to name just a few. But slamming the time machine into full reverse does also not get us to the best solution. Web components are neat, but not exactly the paragon of boilerplate-light developer experience. We need a solution that, without all the baggage of web components, addresses the main downsides of jQuery spaghetti code. Enter plain DOM manipulation in a blocking script, anchored with `document.currentScript`:

```html
<figure class="show-only-one-of-the-below-images">
  <img src="a.avif" alt="" />
  <img src="b.avif" alt="" />
  <img src="c.avif" alt="" />
  <img src="d.avif" alt="" />
  <script>
    {
      const images = document.currentScript.parentElement.querySelector("img");
      const visibleIdx = (images.length * Math.random()) | 0;
      for (let i = 0; i < images.length; i++) {
        images[i].hidden = i !== visibleIdx;
      }
    }
  </script>
</figure>
```

Like _ye olde j-query scrippt_, the above pounds the DOM into shape with brute force. Unlike jQuery scripts, we not only skip on dependencies but also couple the script to the associated DOM in a reusable fashion. The JavaScript lives right next to the markup it belongs to, and there are no class name collisions to consider. To add CSS to the mix, we can make use of the (in comparison) brand-spanking `@scope` rule:

```html
<figure>
  <img src="a.avif" alt="" />
  <img src="b.avif" alt="" />
  <img src="c.avif" alt="" />
  <img src="d.avif" alt="" />
  <script>
    {
      const images = document.currentScript.querySelector("img");
      const visibleIdx = (images.length * Math.random()) | 0;
      for (let i = 0; i < images.length) {
        images[i].hidden = i !== visibleIdx;
      }
    }
  </script>
  <style>
    @scope {
      :scope {
        /* styles for <figure> */
      }
      img {
        box-shadow: 0 0 1em #0003;
      }
    }
  </style>
</figure>
```

With zero dependencies required, this establishes a pattern for frontend components by convention. Styles are scoped, effects of scripting are (thanks to `document.currentScript`) contained, and reusability is guaranteed. It almost looks like a component from certain frameworks, just without any framework required. A server-side markup generating mechanism could trivially leverage this pattern to deliver frontend components without any dedicated frontend logic.

Components in their various incarnations are all overrated, since no one size fits all, and paying for developer convenience with bytes and brittle build processes is questionable. Components _as a concept_ are worth their weight in gold, and with the right outlook, conceptual components can be found everywhere—even in the combination of the worst and oldest with the latest and greatest web platform features.

## Use case 2: non-FOUC dark mode settings (new rendering stage between SSR and CSR)

Suppose a dark mode toggle UI exists on a web project, and the user's choice gets stored in local storage. This sounds like a reasonable setup, but there is an issue flickering in the dark mode: the user's choice needs to be retrieved and applied to the web page _as soon as possible_, lest the dreaded Flash Of Unstyled Content ruin our day. The very last thing we need in this situation is a module's leisurely loading and deferred execution; the `isDark` and `isLight` classes need to be on the `<body>` as soon as there is a `<body>`. This is precisely what a blocking script is good for:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width" />
    <title>Document</title>
    <style>
      body.isDark {
        background: #000;
      }
      body.isLight {
        background: #fff;
      }
    </style>
  </head>
  <body>
    <script>
      // Block to keep the global scope clean
      {
        let mode = window.localStorage.getItem("mode");
        // Only sets classes when the user has made an active choice
        document.body.classList.toggle("isDark", mode === "dark");
        document.body.classList.toggle("isLight", mode === "light");
      }
    </script>
    <!-- exciting content -->
  </body>
</html>
```

The discerning reader may take issue with the absence of `document.currentScript` in the above snippet, but there is an even larger problem at play. By reading random data and slapping arbitrary classes on whatever element strikes our fancy, we are dangerously close to recreating the worst jQuery-style spaghetti code sins of the past. Should, discounting simple examples like in the previous chapter, proper development practices not revolve around components? Well, yes! A web component that manages the dark mode selection all on its own sounds like a great idea:

```html
<!-- slow-loading giant web component implementation -->
<script type="module" src="./dark-mode-toggle.js"></script>

<dark-mode-toggle mode="dark"></dark-mode-toggle>

<style>
  :root:has(dark-mode-toggle[mode="dark"]) {
    background: #000;
  }
  :root:has(dark-mode-toggle[mode="light"]) {
    background: #fff;
  }
</style>
```

The component can provide the UI, write to local storage, and keep its `mode` attribute up to date to track user selection and to provide something for CSS to hook into. But here, the specter of FOUC rises again: how does the component's _initial_ `mode` value come to pass? We can hardly leave this task to the web component itself, as it won't initialize before its implementing JavaScript class loads and runs its constructor. This is where `document.currentScript` finally grabs a steel chair and enters the ring:

```html
<!-- slow-loading giant web component implementation -->
<script type="module" src="./dark-mode-toggle.js"></script>

<dark-mode-toggle mode="dark"></dark-mode-toggle>
<!-- runs instantly after the parser consumed <dark-mode-toggle> -->
<script>
  {
    let mode = window.localStorage.getItem("mode");
    if (mode) {
      document.currentScript.previousElementSibling.setAttribute("mode", mode);
    }
  }
</script>

<style>
  :root:has(dark-mode-toggle[mode="dark"]) {
    background: #000;
  }
  :root:has(dark-mode-toggle[mode="light"]) {
    background: #fff;
  }
</style>
```

The web component initializes only after its implementation module has loaded and just before `DOMContentLoaded` fires—far too late to set the `mode` attribute. But the tried-and-true blocking script runs not only at the right time but also has a pointer to the right place. The script, built as an addendum to the `<dark-mode-toggle>` element, navigates to `document.currentScript.previousElementSibling` to set the mode. That the web component is at this point neither initialized nor aware that a `mode` attribute is even supposed to exist is not relevant for the CSS to take effect. A possibly more clean approach nests the script inside the target element and sets it up to self-destruct after its work is done:

```html
<script type="module" src="./dark-mode-toggle.js"></script>

<dark-mode-toggle mode="dark">
  <script>
    {
      let mode = window.localStorage.getItem("mode");
      if (mode) {
        document.currentScript
          .closest("dark-mode-toggle")
          ?.setAttribute("mode", mode);
      }
      document.currentScript.remove();
    }
  </script>
</dark-mode-toggle>

<style>
  :root:has(dark-mode-toggle[mode="dark"]) {
    background: #000;
  }
  :root:has(dark-mode-toggle[mode="light"]) {
    background: #fff;
  }
</style>
```

This pattern establishes what boils down to **a third step between DOM-oriented client-side rendering and static HTML-producing server-side rendering**. We do receive (possibly SSR'd) markup from the server, but we selectively augment it by messing with the HTML parser's result as it is generated. Only then do we hand it off to client-side logic with all its lazy-loaded, non-blocking modern-web-development-ness.

## document.currentScript all the things?

If there exists one thing that, god willing, someday brings down the entire tech industry, it is the obsession with finding the one true solution to all problems. JavaScript, blockchains, and racist chatbots may have their uses, but the one tech to solve all problems they are not. And neither is `document.currentScript`. Rather, it's that one weird wrench in your toolbox that's just what you need in some circumstances—provided you remember that it's there. A few pointers for when and how to use said wrench:

- **Keep blocking scripts small and fast.** It is neat that we can interrupt the HTML parser, but this is the kind of spice that benefits from discerning use. Stick SSR'd data onto your components, set dynamically determined attributes, attach the odd event listener, but reconsider before going all in on blocking everything.
- A rarely appreciated feature of non-module scripts is that they _can_ import ECMAScript modules using **dynamic `import()`.** Loading huge dependency trees in this manner does not get you much compared to going with a straight module from the start, but it is something to keep in mind.
- Consider the performance implications of assembling HTML on the fly. Resources (images, scripts, etc.) added via JavaScript are invisible to the [browser's preload scanner](https://web.dev/articles/preload-scanner), which you may want to mitigate with `<link rel="preload">` —or, in case you intend to use `import()`, with `<link rel="modulepreload">`. The preload links can then, of course, be added in blocking scripts again.

Slop generators and framework-brained bros can dazzle product managers and other rubes through the volume of their… works, but what they can't do is _understand_ how the web platform works. Coming up with novel ideas and sticking to your guns (guns of caliber “weird counter-intuitive pattern that actually works”) in the face of common wisdom is something that will forever be a human's job—provided we manage to keep our wits and qualifications about us.
