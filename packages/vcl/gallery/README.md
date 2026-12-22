# [VCL](https://vcl.github.io/vcl/) gallery

Image gallery.

## Features

Allows directionally browse in a list of images.
The current image is shown at its native size with two button controls
for forward and backward navigation.
A transparent pane covering the clear diameter of the image can be used as
active area for user interaction. The pane is splitted vertically in the middle
to allow for controls corresponding to the buttons.
An optional thumbnail bar allows to visualize the current window within within
the whole gallery.
The inline styles are only added for display purposes and are not needed in the ng-vcl - only the seperator between body and thumbnails needs to be added manually.

## Usage

Add `framed` to the thumbnail host to display a border around each button.
The second thumbnail below matches the displayed image.

[Gallery with framed thumbnails](/demo/example-thumbnails.html)

Omit `framed` for the default appearance. Compare the default, framed,
compact and custom square thumbnails below.

[Thumbnail variations](/demo/example-framed.html)

## Classes

- `gallery`
- `gallery-body-norow`
- `gallery-body-row`
- `gallery-header`
- `gallery-content`
- `gallery-prev-button`
- `gallery-next-button`
- `gallery-prev-pane`
- `gallery-next-pane`
- `gallery-images-container`
- `gallery-image`
- `gallery-footer`
- `gallery-thumbnails-host`
- `gallery-thumbs`
- `gallery-thumbs-container`
- `gallery-thumb-wrapper`
- `gallery-thumb`

## Modifiers

### For `gallery`
- `navigation-buttons-on-hover`

### For `gallery-thumbnails-host`

- `framed` adds a padded border and centers the image.
- `framed compact` reduces the button size and spacing.
- `framed rounded` increases the corner radius.

### For `gallery-thumb-wrapper`

- `selected`

## Variables

- `$gallery-bg-color`
- `$gallery-header-color`
- `$gallery-header-bg-color`
- `$gallery-footer-color`
- `$gallery-footer-bg-color`
- `$gallery-initial-buttons-opacity`
- `$gallery-thumbnail-selected-border-color`
- `$gallery-thumbnail-hover-bg-color`

## Framed thumbnails

Add `framed` to `.gallery-thumbnails-host`. Use a native button with
`type="button"` for each wrapper. Keep `selected` and `aria-pressed`
synchronized when selection changes. Tab moves focus and Enter or Space
activates a button. Native `disabled` removes it from the tab order.
The examples show static selection states. Application code owns selection.

Use `compact` for 4rem × 3rem buttons with tighter spacing, and `rounded`
for 1rem corners. Set properties on the host to override these presets.
The following names all start with `--gallery-thumbnail-`.

| Suffix | Framed default |
| --- | --- |
| width / height | 7rem / 5rem including border and padding |
| gap / padding | 0.75rem / 0.25rem |
| border-width / border-radius | 0.125rem / 0.375rem |
| border-color | `$gray-light-2` |
| background-color | transparent |
| selected-border-color | `$gallery-thumbnail-selected-border-color` |
| hover-bg-color | `$gallery-thumbnail-hover-bg-color` |
| focus-color | `$button-outline-focus-color` |
| object-fit | contain |

Match width and height for squares. Use a transparent border for a selection-only
frame and `cover` for centered cropping. Horizontal and vertical strips share
these settings. Constrain the parent height for vertical scrolling.
