# Panhelp

Show or hide help fields in the Kirby Panel with a single toggle button.

<!-- Add a short GIF or screenshot here: the toggle button switching help fields on and off -->

## Why

Clients and editors who do not use Kirby every day often appreciate a short reminder of what each part of the Panel does. But filling blueprints with `info` fields that are always visible clutters the interface and gets in the way of people who already know what they are doing.

Panhelp adds a new field type, `helpinfo`, that is shown or hidden depending on a toggle button (`?`) placed in the Panel's view buttons. Editors who need the help turn it on. Everyone else turns it off and keeps a clean interface.

## Requirements

- Kirby 6 (Panhelp does not work with Kirby 5 or older)
- The PHP version required by Kirby 6

## Installation

### Composer

```
composer require sergeoswald/kirby-panhelp
```

### Download

Download this repository and copy it to `/site/plugins/panhelp`.

## Setup: add the button to the Panel

The toggle is a Panel view button. Add `aide` to the `viewButtons` option in `site/config/config.php`, on the views where you want it:

```php
<?php

return [
    'panel' => [
        'viewButtons' => [
            'page' => ['open', 'preview', 'settings', 'languages', 'status', 'aide'],
            'site' => ['open', 'preview', 'languages', 'aide'],
        ],
    ],
];
```

> **Warning:** this option defines the complete list of buttons for each view type. If you only write `['aide']`, the default buttons disappear. Compare with the buttons you see in your Panel today and keep the ones you need (for example `versions`).

The button shows a question mark. It is highlighted when help is displayed and neutral when help is hidden.

## Usage

Use the `helpinfo` field type in your blueprints and add the `whenhelp` option:

```yaml
fields:
  helpHidden:
    type: helpinfo
    text: "You can display the help with the button at the top of the page."
    whenhelp: false

  helpVisible:
    type: helpinfo
    theme: positive
    text: |
      <h3>Writing tips</h3>
      <p>Details for editors who are new to the Panel.</p>
    whenhelp: true
```

`helpinfo` is built on Kirby's core `info` field and accepts its options, such as `label`, `theme` and `text`. The text can use Markdown, KirbyText or HTML.

### The `whenhelp` option

| Value | The field is shown… |
|---|---|
| `true` | only when help is **on** |
| `false` | only when help is **off** |
| not set | always (like a regular `info` field) |

Setting `whenhelp: false` is handy for a short message such as "You can display the help with the button at the top of the page", which disappears as soon as help is turned on.

### Combining with Kirby's `when`

`whenhelp` works alongside Kirby's own `when` option, and both conditions must be met for the field to appear. A `helpinfo` field hidden by `when` stays hidden, whatever the state of the help button.

## How it works

`helpinfo` sends the `whenhelp` option to the Panel, where the field marks itself with a `data-whenhelp` attribute. The toggle button stores its state in the browser and sets a `data-aide` attribute on the `<html>` element. A few lines of CSS hide the fields that do not match the current state, together with the grid cell that contains them, so no empty space is left behind.

## Limitations

- **Kirby 6 only.** The plugin relies on field classes and Panel APIs introduced in Kirby 6.
- **The state is stored in the browser** (`localStorage`). It is kept per browser and device, not per user account, and it is not synchronized between open tabs. Help is shown by default.
- **The CSS depends on the Panel's markup** (the `.k-column` class). A future Kirby update could require an adjustment of the plugin.

## License

MIT. See [LICENSE.md](LICENSE.md).
