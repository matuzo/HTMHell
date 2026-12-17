---
title: "Nesting in HTML and its impact on accessibility "
author: "Cristian Díaz"
author_bio: "Cristian is a Front-End developer and accessibility auditor from Colombia. He enjoys writing about what he learns in his blog and he decided to focus his career on helping to make web content more accessible to everybody. His main areas of expertise are HTML, CSS, and Web accessibility."
date: 2026-12-22
author_links:
  - label: "Website"
    url: "itscrisdiaz.com/links/"
    link_label: "itscrisdiaz.com"
  - label: "Bluesky"
    url: "https://bsky.app/profile/itscrisdiaz.com"
    link_label: "@itscrisdiaz.com"
  - label: "Mastodon"
    url: "https://front-end.social/@ItsCrisDiaz@mastodon.social"
    link_label: "@ItsCrisDiaz@mastodon.social"
intro: "<p>This article explains how certain HTML nesting patterns can unintentionally break accessibility, why that happens on a technical level and what considerations to have to avoid a negative impact on accessibility.</p>"
image: "advent26_22"
active: false
---

I have been working as an accessibility auditor for almost three years at the moment of writing this article, and something that I have learned is how HTML hides some complexity beneath its simple structure. I found it fascinating how certain interactions can affect accessibility. Fascinating and a bit frustrating because that can create unintended interactions.

In this article I want to dig into nesting in HTML, read the HTML and ARIA specs and understand the technical details about why certain things are the way they are and what can we learn from it to make sure to write accessible HTML markup.

## Semantics inside interactive elements

One pattern I have noticed a lot when people make elements like disclosure widgets or if they want to add links that also work as headings, they do something like this:

```html
<button>
  <h2>Content</h2>
</button>
```

But when someone does this, something interesting happens: all semantics of the elements inside the button are lost! Why does that happen? Well, the answer resides in a feature those elements have: **presentational children.** According to the [Accessible Rich Internet Applications (WAI-ARIA) 1.2 specification](https://www.w3.org/TR/wai-aria-1.2/#childrenArePresentational):

> The DOM descendants are presentational. User agents SHOULD NOT expose descendants of this element through the platform accessibility API. If user agents do not hide the descendant nodes, some information may be read twice.

That means that when you add semantic content inside of an element that has the presentational children attribute set to true, all semantic meaning of the nested elements is lost. And that behavior makes perfect sense: when you add content inside an element with this property, you’re using that content as the element’s accessible name, and if the nested content’s semantic meaning would be readable, we’d have confusing screen reader announcements. If the presentational children property would be set to false, we’d hear something like “Button. Heading Level 2 content”, but with presentational children, it’d sound like “Button. Content” which creates a much cleaner experience. That is at least in theory, because, as Steve Faulkner explained it in his article [Respect your children - TPGi](https://www.tpgi.com/respect-your-children/) the behavior varies depending on the combination of browser and screen readers, but it is important to know that regardless of this, **the intention is that content that has this property does not expose the children’s semantics.**

What if we want to keep the heading structure to help screen reader users to navigate a page easier? The best solution would be to nest the interactive element inside the content with semantic meaning we want, like so:

```html
<h2>
  <button>Content</button>
</h2>
```

This way we ensure there are no unintended interactions while keeping the semantics. To wrap up this section, here's a list of roles that have the presentational children property:

- `button`
- `checkbox`
- `img`
- `menuitemcheckbox`
- `menuitemradio`
- `meter`
- `option`
- `progressbar`
- `radio`
- `scrollbar`
- `separator`
- `slider`
- `switch`
- `tab`

There is also a special case worth mentioning: the `<a>` tag is also an interactive element, but it does **not** have the presentational children property.

## Nesting interactive elements

Now, it’s time for a little extension of this topic. Let’s look at this example:

```html
<article>
  <a href="#">
    Product name
    <button aria-pressed="true">Add to favorites</button>
  </a>
</article>
```

As mentioned in the previous section, the **presentational children** property should not expose the inner content’s semantics, but there are exceptions, as mentioned in the [Accessible Rich Internet Applications (WAI-ARIA) 1.2 specification](https://www.w3.org/TR/wai-aria-1.2/#tree_exclusion) in the section **Excluding Elements from the Accessibility Tree**

> Any descendants of elements that have the characteristic "Children Presentational: True" unless the descendant is not allowed to be presentational because it meets one of the conditions for exception described in [Presentational Roles Conflict Resolution](https://www.w3.org/TR/wai-aria-1.2/#conflict_resolution_presentation_none). However, the text content of any excluded descendants is included.

The **Presentational Roles Conflict Resolutions** is a series of rules the browser has in mind to ensure elements with `role="presentation"` or elements with the property presentational children set to true that decide when to expose a role or not. In this case it is exposed, that is because the role of interactive elements is essential to understand the functionality. Worth mentioning that, as mentioned previously, links **don't** have a presentational children property, but given its functionality as an interactive element, this set of rules are still relevant to how they expose nested elements.

With that in mind, does that mean this pattern is ok? No, it absolutely is not, part of the reason for this is _exactly_ because both roles are exposed, which create pretty confusing announcements. Coming back to my example, it'd read something like “Link. Product Name. Button. Add To Favorites” which does not leave clear the function of this element. Is it a link or a button? Both have different functionalities, creating a confusing experience for screen reader users.

And that’s _if_ gets announced! As mentioned in the previous section, this can vary between screen readers and browser combinations, some screen readers might not even announce the tab stop the button would create at all! That’s without mentioning the keyboard interactions and Focus Order issues it would create.

On top of **all that**, it is important to consider that when you read the HTML specs of interactive element like links or buttons, you'll find out that their content model does not allow nested interactive content, for example, in the [HTML specs for the `<a>` element](https://html.spec.whatwg.org/multipage/text-level-semantics.html#the-a-element) you'll find this in the **Content model** specification:

> Content model: Transparent, but there must be no interactive content descendant, a element descendant, or descendant with the tabindex attribute specified.

All this is to say that, even if theoretically the roles would get announced according to the **Presentational Roles Conflict Resolution** specification, this pattern can create multiple issues.

If you need to make a pattern that includes a link and a button, what should you do? First, make sure the different interactive elements are not nested, like so:

```html
<article>
  <a href="#">Product name</a>
  <button aria-pressed="false">Add to favorites</button>
</article>
```

Second, if the design requires some overlap or some “illusion” of nesting, it’s better to use CSS to position those elements instead.

## Using `<header>` or `<footer>` inside different elements

Now, not all interesting interactions of nesting elements I want to cover in this article have a negative impact. My next pick can be handy for styling purposes: `<header>` and `<footer>` are elements that are normally used at the start and the end of a page, respectively. Something very interesting is that they have different semantic meanings depending on where you use them. Let’s take a look at this example

```html
<header>
  <h1>Page</h1>
</header>

<main>
  <section aria-label="Content">
    <header>
      <h2>Content</h2>
    </header>
    <p>Content</p>
    <footer>
      <p><strong>Made by:</strong> Cristian</p>
    </footer>
  </section>
</main>

<footer>
  <p>Copyright Text</p>
</footer>
```

Now let’s take a look and how this content is exposed in the accessibility tree:

![Screenshot of the accessibility tree of the previous example. First the banner region containing a heading labeled “Page.” The main region follows, labeled “Content,” which exposes the header as "sectionheader:" with a heading “Content,” a paragraph with the text “Content,” and the footer is exposed as "sectionfooter:" containing a paragraph with bold text “Made by:” followed by the name “Cristian.” After that, a contentinfo landmark includes a paragraph with the text “Copyright Text.”](o6ICi51.png)

When you use `<header>` and `<footer>` and you have the `<body>` as the nearest ancestor, they’ll gain the respective `banner` or `contentinfo` roles that expose them to the accessibility tree as landmarks.

However, if the closest ancestor of those elements are ones that work as **sectioning content,** those tags will not work as headers or footers of that respective section and instead, they'll be exposed as an element with the `generic` role. Well, to be more specific, they are shown as `sectionheader` and `sectionfooter`, which were added in [ARIA 1.3 Specs](https://w3c.github.io/aria/#sectionheader) but they have no inherent ARIA role, so for all practical purposes, it is a `generic` container.

A **sectioning content** can be defined as HTML elements that change the scope of `<header>` and `<footer>` tags, which changes how they are exposed to the accessibility tree. To be more precise, the elements that act as sectioning content are `<article>`, `<aside>`, `<nav>`, `<main>` and `<section>`.

This is an interaction that makes sense. A section like this often has its own introductory content or navigation aids, which belong in a `<header>`, and additional information at the end, which belongs in a `<footer>`. Because both elements are scoped to the section that contains them, you can use them this way intuitively and without causing accessibility issues.

And as a final note: that can be handy for styling, too. Next time you find a sectioning content element, you know you can use those elements if it makes sense and it won’t cause any accessibility issues.

## Nesting certain elements inside interactive elements

This is a very interesting interaction I have noticed on some sites I have audited.  
Let’s try a little exercise: What is the accessible name of this button?

```html
<button>
  <figure>
    <img src="" alt="Image" />
    <figcaption>Test</figcaption>
  </figure>
</button>
```

If your answer is “Image Test”, I am afraid to tell you it’s incorrect. The answer is…the button has no accessible name…kind of…it's complicated. Let's start with the basics: when you check the element in the accessibility tree, this is what you'll get:

![Developer tools tree view showing a button element with focusable: true, containing a figure with an image labeled ‘Image’ and a figcaption containing static text ‘Test’. The accessibility tree is exposing the button as an element with no accessible name.](aZ4tvBm.png)

Normally, a button gets its accessible name with the content that is inside it, but in this case, the accessibility tree is exposing it as a button with no accessible name! Why did that happen? To answer that question, we need to understand how elements get an accessible name.

This answer is in the [ARIA specification](https://w3c.github.io/aria/#namefromcontent). There are three scenarios:

- The author provides an explicit accessible name with attributes like `aria-label`, `aria-labelledby` or `title`.
- The element is able to get an accessible name from the content.
- The element is unable to get an accessible name.

Some elements **are unable to get an accessible name from the content**, and when you add them as the only direct child of an interactive element such as `<a>` or `<button>`, they don't provide an accessible name for their parent since they don’t have one themselves.

Now, which HTML elements show that behavior? For starters, three of the **sectioning content** elements I mentioned in the previous section ( `<article>`, `<aside>` and `<nav>`).

`<section>` is kind of an exception because unless this element has an explicit accessible name, the section will have a `generic` role (the same one as a `<div>`), which will create no conflict in terms of how interactive elements get their accessible name. However, if you add an accessible name to the `<section>`, the `<button>` gets his name from the `<section>`.

As we now know, `<figure>` is another case, since this element only can get an accessible name if the author provides it. `<blockquote>` has the same behavior as well.

Now, one thing is the intention, and other thing is what happens in practice, and this is where things start to get complicated. You'll see, this is intended behavior according to the specs, but screen readers can go beyond the specs in order to create a better experience for screen reader users.

This "repair heuristics" approach some screen readers take in this specific case makes total sense: if you add content inside an interactive element as a `<button>` or an `<a>` tag, it is likely you meant the content of it to behave as the accessible name, so in order to not create unlabeled interactive elements, they go beyond the specs and make sure the content is taken as part of the accessible name.

Now, what exactly happens when you start testing those behaviors? Well, to answer that, I created [A CodePen recreating the scenarios mentioned in this section](https://codepen.io/ItsCrisDiaz/pen/NPNQWpp). 

<details>

<summary><strong>Demo of the code I used</strong></summary>

```html
<h1>Accessible name testing</h1>

<h2><code>figure</code> inside a button</h2>

<button>
  <figure>
    <img src="" alt="Image" />
    <figcaption>Test</figcaption>
  </figure>
</button>

<p>
  The results of this component are also relevant with <code>article</code> and
  <code>blockquote</code> since they have the same behaviors
</p>

<hr />

<h2>Unnamed landmark inside a button</h2>

<button>
  <aside>
    <p>Aside content</p>
  </aside>
</button>

<p>
  The results of this component are also relevant with unnamed landmarks
  <strong>With the exception of <code>section</code></strong>
</p>

<h2>Named landmark inside a button</h2>

<button>
  <aside aria-label="Additional information">
    <p>Aside content</p>
  </aside>
</button>

<p>
  The results of this component are also relevant with named landmarks
  <strong>With the exception of <code>section</code></strong>
</p>

<hr />

<h2>Unnamed <code>section</code> inside a button</h2>

<button>
  <section>
    <p>Section content</p>
  </section>
</button>

<h2>Named <code>section</code> inside a button</h2>

<button>
  <section aria-label="Page section">
    <p>Section content</p>
  </section>
</button>
```

</details><br>

I tested with a combination of screen readers and browsers:

- NVDA 2026.3.2 with Chrome
- NVDA 2026.3.2 with Firefox
- JAWS 2025.2506.170 with Chrome
- JAWS 2025.2506.170 with Firefox
- TalkBack with Chrome
- VoiceOver (iOS) with Safari


### Now, with NVDA, both in Chrome and Firefox, we get this:

- `<figure>`: Image, graphic. Caption. Test button
- Unlabeled landmark: Complementary landmark. Aside content. Button
- Labeled landmark: Additional information. Complementary landmark. Aside content. Button
- Unlabeled `<section>`: Section content. Button
- Labeled `<section>`: Page section, region. Section content. Button

NVDA has a repair ruleset that takes all those buttons that appear as unlabeled in the accessibility tree, and ensures they use the content to provide an accessible name. With landmarks, the landmark role is announced as well. Using an unlabeled `<section>` has, as mentioned before, no effect.

### With JAWS (both in Chrome and Firefox) and TalkBack with Google Chrome, we get this:

- `<figure>`: Unlabeled button
- Unlabeled landmark: Unlabeled button
- Labeled landmark: Additional information. Button
- Unlabeled `<section>`: Section content. Button
- Labeled `<section>`: Page section. Button

JAWS and TalkBack _don't_ seem to have any repair ruleset in this case, so the nested elements that do not get an accessible name (`<figure>` and the unlabeled landmarks) are announced as unlabelled buttons. The buttons that have labeled landmarks, use the landmark's accessible name as the button's label. Once again, an unlabeled `<section>`doesn't create any issue.

### With VoiceOver (iOS) and Safari, we geht this:

- `<figure>`: Test. button
- Unlabeled landmark: Aside content. Button
- Labeled landmark: Additional information. Button
- Unlabeled `<section>`: Section content. Button
- Labeled `<section>`: Page section. Button

This is very interesting, there is a repair ruleset but it has very different results than the ones we saw with NVDA: on the `<figure>` element, it is completely ignoring the image and it's using only _Test_ as an accessible name! And regarding landmarks, if the landmarks have an accessible name, the buttons will use that as an accessible name as well. If they don't, they'll use the content as the button's accessible name instead.

Now, all these inconsistencies should be enough argument to avoid them. You may think these examples are nothing you'd find on a real site, but the truth is, I have seen those cases. In fact, that was the main reason I decided to write this article in the first place.

While I haven't seen developers nest a whole landmark inside an interactive element, I have seen them nesting `<article>` and `<figure>` tags inside links or buttons, creating this issue. That pattern was chosen because it is intended that the whole element's area is clickable. There are way better ways to do that, instead of wrapping the whole container in an `<a>` or a `<button>`, the best way is to add the link/button markup only to the intended content, like so:

```html
<figure>
  <img src="" alt="Testing" />
  <figcaption>
    <a href="#">Card name</a>
  </figcaption>
</figure>
```

And if you need to make the whole area clickable, use CSS. Heydon Pickering showed a great way to make this in his blog **Inclusive Components,** more specifically in his [Cards](https://inclusive-components.design/cards/) pattern when they talk about how to use a pseudo-element to ensure the whole area can be clicked.

## Wrapping up

How you write your HTML matters, and these nesting interactions are proof of it. These patterns are based on real-life issues I have found while doing accessibility audits, and the ones that caused serious problems could have been prevented with some understanding of how HTML works.

Next time you write HTML, keep in mind how these interactions can make or break your site's accessibility. I hope this article has sparked your curiosity about why some HTML elements work the way they do!
