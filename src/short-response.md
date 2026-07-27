# Short Response Questions

Answer the following questions in your own words. Each response should be 2-4 sentences.

## Question 1: HTML Structure

What is the difference between the `<head>` and `<body>` sections of an HTML document? What kind of content goes in each?

**Your Answer:**
- The ``head`` contains information about the webpage that is not shown on the page.
- The ``body`` contains content that users actually see on the page like text, images, buttons, and links.



## Question 2: Semantic HTML

Why should we use semantic elements like `<header>`, `<main>`, and `<footer>` instead of using `<div>` tags for everything?

**Your Answer:**
- The reason we should use semantic elements is because it helps screen readers understand the page in order to help users with disabilites navigate through the page. 
- Easier for developers to read and maintain the layout.
- Helps search engines understand the structure.


## Question 3: CSS Selectors

Given the following HTML:

```html
<ul>
  <li class="vegetable">Carrots</li>
  <li class="vegetable">Broccoli</li>
  <li class="fruit" id="favorite">Mango</li>
</ul>
```

Write THREE different CSS rules:
1. One that makes ALL list items have a `yellow` background
2. One that makes only the vegetables have `green` text color
3. One that makes only the Mango `bold`

**Your Answer:**

```css

li {
  background-color: yellow
}
.vegetable {
  color: green
}
#favorite {
  font-weight: bold
}

```


## Question 4: The Box Model

In your own words, explain the four parts of the CSS box model (content, padding, border, margin). What is the purpose of each part?

**Your Answer:**
- ``Content``is the actual text or image inside the element.
- ``Padding`` Is the transparent space between the content and the border, it is for creating breathing room for the content inside of the element.
- ``Border`` is the line around the content and padding. It's purpose is to separate each section.
- ``Margin`` is the space outside of the border that separates elements from others.

## Question 5: Box-Sizing

What problem does `box-sizing: border-box` solve? Why do we include it in a CSS reset at the top of our CSS files?

**Your Answer:**
- ``Box-sizing: border-box`` solves the problem of elements being larger than expected when borders and padding are added. We include it in a CSS reset so that layout dimensions stay consistent and prevent unexpected element sizes and it makes it easier to calculate widths when desinging pages.

## Question 6: Display Property

What is the difference between `display: block`, `display: inline`, and `display: inline-block`? Give an example of when you might use `inline-block`.

**Your Answer:**
- ``display: block`` takes up the full width of its container and starts a new line.
- ``display: inline`` Only takes up the width as needed and does not start a new line. 
- ``display: inline-block`` flows with text but allows width, height, padding, and margin elements.

Ex: You would use ``inline-block`` for navigation links that you want side by side but still have specific padding and sizes..

