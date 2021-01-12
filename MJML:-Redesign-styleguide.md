* [Intro](#intro)
* [Layout specifics](#layout-specifics)
  * [Base](#base)
  * [Head](#head)
* [Styles: General Information](#styles-general-information)
  * [Initialization specifics](#initialization-specifics)
  * [Files structure specific](#files-structure-specific)
    * [Global styles](#global-styles)
    * [Components](#components)    
  * [Outlook App hack](#outlook-app-hack)
* [Components](#components)
  * [Card](#card)
    * [Layout](#layout)
    * [Styles](#styles)
  * [Varieties of components](#varieties-of-components)
  * [Individual styles](#individual-styles)
* [Extra](#extra)
  * [Variables](#variables)
  * [Mixins](#mixins)
  * [Helper classes](#helper-classes)
* [Redesigned emails](#redesigned-emails)
  * [Booking](#booking)
  * [Membership](#membership)


# Intro
To start redesign of any email we need:
1. Find the configuration `~_mailer.rb` file appropriate to the purpose of the email in `app/mailers/front`.
2. Find the email name you need and add commands:
    1. `disable_roadie` - because `mjml` uses its own `roadie`. FYI _**Roadie** - is intended to help compile css `inline` or as a `head styles`_;
    2. `@_action_has_layout = false` - for disable old `html` layout for render our custom `mjml` layout that intended for our purposes;
    3. example [![image.png](https://i.postimg.cc/prRRxNcb/image.png)](https://postimg.cc/vgqpLKd3) 
3. Find the directory with the mail and its components for further structure moving from `html.slim` to the `mjml` layout;
4. Create the file with the same name as specified in `~_mailer.rb` as mail method name that you want to redesign and add extension `.mjml`;
5. Move data from old templates to `mjml`;
    1. If moving of data from the old templates is somehow complicated - move all the involved files to the temporary folder `bckp` (backup), after moving all the involved components don't forget to delete the folder;
    2. Before moving/deleting, make sure that no template or other project components use these components/files.


# Layout specifics
This section describes the required components of each email.

## Base
The base of each email looks like this:
```slim
- layout_name = 'confirmed'

mjml[owa="desktop"]
  = render "front/booking_mailer/base/head", layout_name: layout_name

  mj-body[css-class="mj-body mail-body padding--v--s--this padding--h--s--this bg--body-bg-color--this direction--#{locale_direction}"]
    = render "front/booking_mailer/base/outlook_fix", layout_name: layout_name
    
    // components goes here
```
***

```slim
- layout_name = 'confirmed'
```
`layout_name` variable needed for targeting and creating individual conditions for each or for a group of mails.
***

```slim
mjml[owa="desktop"]
```
`[owa="desktop"]` attribute will force desktop display on outlook. Otherwise outlook will display mobile version since it ignores media queries.
***

```slim
= render "front/booking_mailer/base/head", layout_name: layout_name
```
`front/booking_mailer/base/_head.mjml` partial contain main `head` **attributes** and **styles**. More info about [Head specific](#head-specific)
***

```slim
mj-body[css-class="mj-body mail-body padding--v--s--this padding--h--s--this bg--body-bg-color--this direction--#{locale_direction}"]
```
`mj-body[css-class=" ... "]` - starting point of content of any mail. Here should be classes responsible for **padding** and **background** and **text direction** of concrete mail. 
***

```slim
= render "front/booking_mailer/base/outlook_fix", layout_name: layout_name
```
The mails also makes use of additional partial with styles directly in `body` to support **Outlook App** for mobile. More info about [Outlook App hack](#outlook-app-hack)


## Head
`front/booking_mailer/base/_head.mjml` - consist of:
```slim
mj-head
  mj-raw
    meta[name="format-detection" content="telephone=no, address=no"]
  mj-attributes
    mj-all[font-family="Helvetica-Neue,Arial,sans-serif"]

  // styles goes here
```
***

```slim
meta[name="format-detection" content="telephone=no, address=no"]
```
For disabling highlighting on addresses and numbers as a links. 
***

```slim
mj-all[font-family="Helvetica-Neue,Arial,sans-serif"]
```
For setting up main font family, but it's not work correctly in Gmail, It's only resets `Roboto` font that setting by default in `mjml`. **Needed extra css rules!** 


# Styles: General Information
We can control the styles by `layout_name` variable and if necessary create separate style files for any mail.

```slim
- if layout_name == 'confirmed_pdf'
    mj-style[inline="inline"] = Rails.application.assets["mjml/emails/booking/inline-#{locale_direction}.css"].to_s.html_safe

- if layout_name == 'user_created'
    mj-style[inline="inline"] = Rails.application.assets["mjml/emails/membership/user_created/inline-#{locale_direction}.css"].to_s.html_safe
    mj-style = Rails.application.assets["mjml/emails/membership/user_created/webkit-#{locale_direction}.css"].to_s.html_safe

- else
    mj-style[inline="inline"] = Rails.application.assets["mjml/emails/booking/inline-#{locale_direction}.css"].to_s.html_safe
    mj-style = Rails.application.assets["mjml/emails/booking/webkit-#{locale_direction}.css"].to_s.html_safe
```

`mj-style[inline="inline"]` - **Primary styles**. Works by the `roadie` principle, this means that the compiler takes styles from the specified file and makes them inline directly in `html` structure.

`mj-style` **only** - `webkit` styles that inserted from the specified file directly into the `head` and used primarily for responsiveness on mobile devices.


## Initialization specifics
`Rails.application.assets["..."]` - path to precompiled css file which is specified in `config/initializers/assets.rb`. More info about [File structure specific](#file-structure-specific)

`.to_s` and `.html_safe` - it's **RoR** methods intended for more trusted safe insertion of compiled style files content.

`#{locale_direction}` - it means `left-to-right` or `right-to-left` direction of content. At the moment **RTL** modification intended only for the Arabic language.


## File structure specific
`app/assets/stylesheets/mjml` - main styles directory.

`app/assets/stylesheets/mjml/emails` - directory of the source code of the styles, the compiled version of which should be included in `config/initializers/assets.rb` file. All mails grouped relative to the task being performed. At the moment, the following groups have been created:

* `/booking/` - responsible for the style of **Confirmed, Payment Reminder, Received, Committed, Cancelled, Invoice Note, Invoice Note with First Installment, Review Ask, Review Ask - Approved** emails.

* `/membership/` - responsible for the style of **User Created/Welcome** _with Gold/Platinum/Diamond HBLC status_ email.

A set of styles for each group of letters includes:

* `inline.scss` - style base of all components. Works by the `roadie` principle, this means that the compiler takes styles from the specified file and makes them inline directly in `html` structure;
* `webkit.scss` - used to adjust the responsiveness of components on devices with a `max-width: 479px`;
* `outlook-app-fix.scss` - styles for **Outlook App** for mobile **only**.

Also `inline/outlook-app-fix/webkit.scss` files has it's own dublicates with exta `-ltr` and `-rtl` marking it is needed for t correct switching between `left-to-right` and `right-to-left` direction of content.

That's how it looks:

[![image.png](https://i.postimg.cc/bNFdy2g3/image.png)](https://postimg.cc/xcM9g8Wz)

**! `If new group of mails is created, it should be necessary specified in 'assets.rb'` !**


### Global styles
`app/assets/stylesheets/mjml/base` - there are three folders for controlling the basic styles of all mails:
  * `-inline/` - main base styles;
    * `helpers.scss` - main helper classes that are intended for more detailed control of **paddings, borders, rounding corners, backgrounds** and etc.
    * `typography.scss` - global styles for **headings, paragraphs, links** and **extra classes** for typography.
  * `-outlook/` and `-webkit/` for specific style control on mobile devices

`app/assets/stylesheets/mjml/_base_imports.scss` - includes shared variables and a color palette from the whole project + variables and mixins related only for mails. **Must be included in `inline/outlook-app-fix/webkit.scss` files**! 


### Components
`app/assets/stylesheets/mjml/components-inline` - **Primary styles** of components. Folder includes:
  * `/component-base/` - responsible for the basic building blocks of each component, specifically for **cards (layout), tables inside cards(content)** and **buttons**.
  * **Mail group folders** - styles to control a specific component in a specific email. At the moment there are only two: `/booking/` and `/membership/`. 


## Outlook App hack
The mails also makes use of additional partial with styles directly in `body` to support **Outlook App** for mobile.
```slim
= render "front/booking_mailer/base/outlook_fix", layout_name: layout_name
```

Partial consists of:
```slim
mj-raw
  style[type="text/css"] = Rails.application.assets["mjml/emails/booking/outlook-app-fix-#{locale_direction}.css"].to_s.html_safe
/[if mso]
  style[type="text/css"] body, table, td, p, a, span { font-family: 'HelveticaNeue', 'Helvetica Neue', Helvetica, Arial, 'Lucida Grande', sans-serif !important; }
```

`mj-raw` - displays raw `html` that is not going to be parsed by the MJML engine. Anything left inside this tag should be raw, responsive `html`.

`/[if mso]` - styles for **Outlook ~ 2016** only


# Components
coming soon. working on it

## Card
### Layout
### Styles

## Varieties of components
## Individual styles


# Extra
## Variables
## Mixins
## Helper classes


# Redesigned emails

## Booking (local links)
* [Confirmed](http://lvh.me:3000/mail_view/confirmed)
* [Payment Reminder](http://lvh.me:3000/mail_view/payment_reminder)
* [Received](http://lvh.me:3000/mail_view/received)
* [Committed](http://lvh.me:3000/mail_view/committed)
* [Cancelled](http://lvh.me:3000/mail_view/cancelled)
* Invoice
  * [Note](http://lvh.me:3000/mail_view/invoice_note)
  * [Note with First Instalment](http://lvh.me:3000/mail_view/invoice_note_with_first_instalment)
* Review
  * [Ask](http://lvh.me:3000/mail_view/review_ask)
  * [Approved](http://lvh.me:3000/mail_view/review_approved)

## Membership
* User Created(Welcome):
  * [Gold](http://lvh.me:3000/mail_view/user_created?status=gold) status
  * [Platinum](http://lvh.me:3000/mail_view/user_created?status=platinum) status
  * [Diamond](http://lvh.me:3000/mail_view/user_created?status=diamond) status