Layout of all emails uses two main components:
* `card_header` - suitable for placing logos (cases which are not in the `front/mailer_components/header`), pictures, photos or titles, which should be in the header of the component;
* `card_body` - it is quite capable of covering a large part in the implementation of components, i.e. responsive and unresponsive two-column components, several types of table styles and custom solutions.

## `card_header`
<details>
<summary>front/mailer_components/card/_card_header.mjml</summary>

```slim
- text_align = local_assigns[:text_center] ? "center" : locale_left

mj-section[css-class="card--header #{local_assigns[:header]}" direction="#{locale_direction}"]
  mj-column[css-class="card--header--container #{local_assigns[:header_container]} " padding="0" width=local_assigns[:container_width]]
    - if local_assigns[:header_image]
      = yield
    - elsif local_assigns[:header_table]
      mj-table[css-class="#{header_table}" align=text_align]
        = yield
    - else
      mj-text[css-class="card--header--content #{local_assigns[:header_text]}" align=text_align]
        = yield
```
</details>


<details>
<summary>Local variables</summary>

- `header` - this attribute is responsible for the style of the component section. Usually used to set indents, radius, borders and background with `css` classes **without** appendix `...--this`.

- `header_container` - this attribute is responsible for the style of the container (in fact, it is `mj-column`) of the component section. Usually used to set indents, radius, borders and background with `css` classes **without** appendix `...--this`.

- `header_text` - activated by default. The component contains only non-table tags (i.e. plain text, h1...h6, p, div, etc.). It can be styled with immediate classes **with** appendix `...-- this`(indents, borders and background);

- `header_image` - `false` by default, if `true` allows to insert pictures in the `mj-image` format;

- `header_table` - inactive by default and rarely used. Activated by the `css` class (existing for your component, or some new one). Allows to implement the most daring design decisions in a table format (your content should starts with `tr: td: ...`). Can be no less functional than the `card_body` component;

- `text_center` - `locale_left` by default, if `true` the text will be centered;

</details>

<details>
<summary>Examples of using</summary>

1. `header_text:` - default state of `card_header` component. For **Titles** or for components that do not need a table layout only.

   ![card-header--title](https://user-images.githubusercontent.com/5006023/78462852-e0874480-76de-11ea-87bb-892437c532f3.png)

   ```slim
   = render layout: "front/mailer_components/card/card_header", locals: { header_text: 'radius--top--this' } do
     h5.text--center.padding--none--this = upcase_html(t('cancellation_fees'))
   ```

2. `header_image: true`:
   * Logos (only cases which are not in the `front/mailer_components/header`)
      ![header-types](https://user-images.githubusercontent.com/5006023/78462213-a2872200-76d8-11ea-8776-61169c60fe61.png)
      ```slim
      = render layout: "front/mailer_components/card/card_header", locals: { header: header_style, header_container: header_container_style, header_image: true } do
        mj-image[ css-class="card--header--logo #{logo_style}" width=logo_width padding="0" href=header_link src=asset_url("front/shared/logo/international_nocom@2x.png") alt=t("front.logo_alt") align=logo_align]
      ```

   * Picture/Photo
      ![picture-photo](https://user-images.githubusercontent.com/5006023/78462371-f6463b00-76d9-11ea-89f9-058ac5f5291d.png)
      ```slim
      = render layout: "front/mailer_components/card/card_header", locals: {header: 'bg--transparent padding--none', header_image: true} do
        mj-image[src=img alt=img_alt href=img_link padding="0"]
      ```

3. `header_table` - activated by the `css` class (existing for your component, or some new one).
   
   * Picture:
      ![custom-photo-in-card-header](https://user-images.githubusercontent.com/5006023/78462434-83898f80-76da-11ea-89a4-a23495f7e930.png)
      ```slim
      = render layout: "front/mailer_components/card/card_header", locals: { header: 'padding--none', header_container: '', header_table: 'bg--transparent--this padding--h--none--this padding--top--xs--this padding--bottom--none--this' } do
       tr: td.text--center:
         img.radius--round width="72" src=asset_url(@referrer.user.avatar_url)
      ```

   * Title:
      ```slim
      = render layout: "front/mailer_components/card/card_header", locals: { header: 'padding--none', header_container: '', header_table: 'bg--transparent--this padding--h--none--this padding--top--xs--this padding--bottom--none--this' } do
        tr: td
          h6.text--center.padding--none--this = t 'front.received_bookings.show.booking_information'
      ```

   * Several columns in the title:
      ```slim
      = render layout: "front/mailer_components/card/card_header", locals: { header: 'padding--none', header_container: '', header_table: 'bg--transparent--this padding--h--none--this padding--top--xs--this padding--bottom--none--this' } do
        tr
          td.left_col
            p = "title for left col"
          td.right_col
            p = "title for right col"
      ```

   * Multiple tables(complex table design) with columns in the header. It can be a "sidebar" design with a picture on the left/right and descriptive/additional text. For example:
      ```slim
      = render layout: "front/mailer_components/card/card_header", locals: { header: 'padding--none', header_container: '', header_table: 'bg--transparent--this padding--h--none--this padding--top--xs--this padding--bottom--none--this' } do
        tr
          td.left_col
            table: tr:
              td.left_col
                p = "title for left col"
              td.right_col
                p = "title for right col"
          td.right_col
            p = "title for right col"
      ```
</details>


## `card_body`
<details>
<summary>front/mailer_components/card/_card_body.mjml</summary>

```slim
- text_align = local_assigns[:text_center] ? "center" : locale_left

mj-section[css-class="card--body #{local_assigns[:body]}" direction="#{locale_direction}"]
  mj-column[css-class="card--body--container #{local_assigns[:body_container]}" padding="0" width=local_assigns[:container_width]]
    - if local_assigns[:other_table_content]
      mj-table[css-class=other_table_content align=text_align]
        = yield
    - else
      mj-table[css-class="mj-table-responsive mj-table-responsive-outlook-fix #{local_assigns[:body_content]}" align=text_align]
        = yield

```
</details>

<details>
<summary>Local variables</summary>

- `body` - this attribute is responsible for the style of the component section. Usually used to set indents, radius, borders and background with `css` classes **without** appendix `...--this`.

- `body_container` - this attribute is responsible for the style of the container (in fact, it is `mj-column`) of the component section. Usually used to set indents, radius, borders and background with `css` classes **without** appendix `...--this`.
- `body_content` - activated by default. Component is created with such `mj-table-responsive mj-table-responsive-outlook-fix` classes, which are suitable for most components, but can also be modified with additional style classes. Allows to implement the most daring design decisions in a table format (your content should starts with `tr: td: ...`);

- `other_table_content` - this component does not use the provided css classes as a `body_content` and it can be customized with its own `css` classes from the beginning;

- `text_center` - `locale_left` by default, if `true` the text will be centered;
</details>


<details>
<summary>Examples of using</summary>

1. `body_content:` - default component. can be customized by extra `css` classes in this attribute:
   ```slim
   - committed_body_content_style = %w[committed].include?(@layout_name) ? "padding--top--xs--this" : "radius--bottom--this"
   = render layout: "front/mailer_components/card/card_body", locals: {body: committed_body_style, body_content: "mj-table-responsive--two-cols bg--white--this " + committed_body_content_style} do
     tr.booking-details--table--row--first
       td.mj-table-responsive--col--wide.border--bottom--body-bg-color--this
         = t_colon "booking_code"
         | &nbsp;
         .font--bold.padding--top--xxs--this: a[href="#{received_booking_url(booking)}"] = booking.code
   ```

2. `other_table_content:` - this component does not use the provided css classes as a `body_content` and it can be customized with its own `css` classes from the beginning:
   ```slim
   = render layout: "front/mailer_components/card/card_body", locals: {body: 'bg--transparent padding--none', body_container: 'border-collapse--initial', other_table_content: 'padding--top--xs--this padding--bottom--xl--this padding--h--l--this'} do
     tr.text--center
       = td_button(btn_style: "btn--primary_membership", label: t("front.referral_mailer.invited.accept_invitation"), link: referral_url(@referral_code))
   ```

</details>
