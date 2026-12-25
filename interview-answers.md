# Interview questions

1. **What are media queries?** CSS rules that apply only when a condition is true, such as screen width or orientation.
2. **Mobile-first vs desktop-first?** Mobile-first writes small-screen styles first and adds `min-width` queries. Desktop-first starts wide and overrides with `max-width` queries. This task is desktop-first because it converts an existing desktop page.
3. **How do you test responsiveness?** DevTools device toolbar, resizing the window and checking on real phones.
4. **Best units?** `%`, `rem`, `em`, `vw`, `vh` and `fr`.
5. **Viewport meta tag?** It tells mobile browsers to match the page width to the device width instead of using a wide virtual screen.
6. **How does flexbox help?** Items can grow, shrink, wrap or switch from a row to a column.
7. **Absolute vs relative units?** Absolute units such as `px` have a fixed CSS size. Relative units depend on something else, such as font size, parent or viewport.
8. **Images?** Use `max-width: 100%; height: auto;`, and `srcset` or `<picture>` to serve different files.
9. **Adaptive vs responsive?** Adaptive uses separate fixed layouts for set screen sizes. Responsive adjusts fluidly to any width.
10. **CSS grid responsiveness?** `grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));` fits as many columns as there is room for, often without media queries.
