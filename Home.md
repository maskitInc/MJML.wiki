# Supported e-mail clients

| Email client  | MJML responsive | @media queries  |
| :------------ | :-------------: | :-------------: |
| Gmail web/app   | ✅ | ❌ |
| Mail app on macOS/iOS | ✅ | ✅ |
| Outlook 365/app | ✅ | ✅ data-outlook-cycle |

**MJML responsive** means using only `mj-column` for responsiveness. `mj-column` is expressed as a percentage, but if the resolution is less than **479px** => all `mj-column` become 100%.

`[class~=classname]` is used for element selection because the email client adds `id` to the beginning of the class name after compilation.

## Gmail web/app

MJML responsive and inline styles only. Gmail got rid of most of attributes and queries to them inside emails 🤷‍♂️
Gmail strips `class` and `id` attributes from all elements but leaves some other attributes intact: _style, title, lang, width, height, alt, href_. But if you want to select some element by `lang` for example => Gmail removes all component attribute names and rules from `<styles>`.

## Mail app on macOS/iOS

Works fine with MJML responsive and @media queries.
The only feature is that @media queries need to be repeated for each element and cannot be designated for a group of elements. Example:

```scss
[class~=offers--list--item] {
  @media #{$below-phablet} {
    padding: $mail-indent_xxs $mail-indent_s !important;
  }

  [class~=offers--list--item--content] {
    td {
      @media #{$below-phablet} {
        display: table-cell !important;
        vertical-align: middle;
        text-align: $left;
      }
    }
  ...
```

## Outlook 365/app

Works fine with MJML responsive and @media queries.
The only specificity is that the @media request must be inside the special hack for the outlook application `[data-outlook-cycle]`. There’s a `mixin` for this:

```scss
@mixin outlook-app-only {
  [data-outlook-cycle] {
    @media #{$below-phablet} {
      @content;
    }
  }
}
```

Usage example:

```scss
@include outlook-app-only {
  // 'Booking' template components styles
  @import '../../components-outlook/booking/require_all';

  // helpers more important than ordinary styles
  @import '../../base-outlook/helpers';
}
```

Content example:

```scss
[class~=card--body--container--left],
[class~=card--body--container--right] {
  > table > tbody > tr > td {
    padding-left: $mail-indent_m !important;
    padding-right: $mail-indent_m !important;
  }
}
```