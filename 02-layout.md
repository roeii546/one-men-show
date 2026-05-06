# 2. Main Page Layout (Grid, Flexbox, Position, Units)

- **CSS Grid (Fundamentals & Place-items):** The main dashboard structure will be built using CSS Grid. It must include a Sidebar, a Header, and a central content area divided into a grid of cards (Bento Box UI).
- **Position:**
  - The Sidebar must be set to `position: sticky` or `fixed` to remain in place during scrolling.
  - Use `position: absolute` for notification badges on profile pictures or icons.
- **Flexbox:** Each card in the content area will be arranged using Flexbox (direction, wrap, alignment). Incorporate `grow`, `shrink`, and `basis` to allow cards to intelligently fill available space.
- **Units:** You must use `rem` for typography (to allow custom adjustment of the base font size), and `vw`/`vh` along with percentages for flexible elements.
