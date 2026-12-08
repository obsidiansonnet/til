# Using `outline` Instead of `border` on `:hover` Prevents Layout Shift

Unlike `border`, which participates in the Layout phase as part of the box model, `outline` is excluded from the box model and exists strictly in the Paint phase.

Consequently, keeping `border-width` fixed and applying `outline` on `:hover` yields zero layout displacement.