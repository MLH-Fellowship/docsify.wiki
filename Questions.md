###  Codebase questions
* I see `toc` and `tpl` being used as parameters many `proto._render...` functions. What do they stand for?
  * `toc` is short for Table of Contents and `tpl` is Template

* What does the magic number `768px` represent in `src/themes/basic/_layout.styl`
  * These are [media query breakpoints](https://ricostacruz.com/til/css-media-query-breakpoints). `768xp` specifically is the width of the iPad
```styl
@media screen and (max-width: 768px)
  .github-corner, .sidebar-toggle, .sidebar
    position fixed

  .app-nav
    margin-top 16px

  .app-nav li ul
    top 30px
```
