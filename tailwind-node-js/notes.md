# Tailwind CSS basics in Paper Stack

These 10 ideas are used in [`index.html`](index.html):

1. **Colors:** `bg-*` sets the background, and `text-*` can set the text color. The page uses pale blue for large areas, orange for the download button, and light green for the “Sample ready” badge.
2. **Width:** `max-w-5xl` limits how wide the navigation row and main content can grow.
3. **Margin:** `mx-auto` gives a width-limited block equal left and right margins, centering it.
4. **Flexbox:** `flex` arranges items in a row by default. `flex-col` stacks them vertically, and `flex-wrap` lets the cards move to a new row when they run out of space.
5. **Alignment:** On the navigation row, `items-center` aligns items vertically and `justify-between` pushes them to opposite ends. `justify-center` centers each row of cards, and `text-center` centers text inside an element.
6. **Padding:** `px-6` adds space inside the left and right edges; `py-12` adds space inside the top and bottom edges.
7. **Typography:** `text-3xl` sets the main heading’s size, and `font-bold` makes it bold. The section heading uses `text-2xl`.
8. **Gap:** `gap-4` sets the space between cards, and `gap-3` sets the space between items inside each card.
9. **Border:** `border` adds an outline, and `border-blue-200` sets its color.
10. **Corners:** `rounded-xl` rounds the card’s corners. Combine it with `bg-slate-50`, `border`, and `p-5` for a basic card with a background, outline, and inner spacing.
