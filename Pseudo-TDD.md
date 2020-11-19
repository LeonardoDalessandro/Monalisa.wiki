You've probably know about CSS pseudo classes before, but what is the "**SCSS pseudo TDD methodology**"?
With this methodology, you organize your code in a highly scalable way and avoid many errors.

### Think, reflect and act!

Let me explain with a practical example...
In this case, we will use a simple vue.js template.

# STEP 1: write markup
```
<template>
 <ul class="c-list">
  <li class="c-list__item--highlight">
    <h2 class="c-list__title">...</h2>
    <p class="c-list__author">...</p>
  </li>
 </ul>
</template>
```