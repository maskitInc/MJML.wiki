# TL;DR
1. Create an email name (for example, "email_name");
2. Add the name of the email to one of the types of letters “PDF”, “Booking”, “Membership” in `app/helpers/application_helper.rb`;
3. Create an executive file "front/app/mailers/front/" + "email_name" + "_mailer.rb";
4. Add method `for_client()` ("for_client" - this means the letter we will receive as a result) to `email_name_mailer.rb`. don't forget about(`disable_roadie`, `@_action_has_layout = false`, `@layout_name = “email_name”`);
5. Add email method in preview for working on localhost


# Scrupulously
### Naming
First of all, in order to create a draft version of the mjml email, you need the name of the new email => for example “new_email”. It is necessary in order to know exactly which group of emails this email belongs to.
Now there are three groups **“PDF”, “Booking”, “Membership”**. These groups mean the difference in visual presentation and styles:
* **PDF** - for letters for printing;
* **Booking** - for consumer letters that are directly related to the reservation;
* **Membershiping** - consumer promotional letters that can be presented in a free style.



`app/helpers/application_helper.rb` - _Here we create a letter in the “Membership” group for example_

```rb
def detect_mail_layout_group(layout_name)
  case layout_name
  when "confirmed_pdf" then "pdf"
  when "confirmed", "payment_reminder", "received", "committed", "cancelled", "invoice_note", "review_ask", "review_approved", "review_rejected", "basket_abandonment_remind", "add_transfers_offered", "transfer_ask_for_details", "transfer_confirm_receipt", "modification_request_received", "dont_lose_your_points" then "booking"
  when “new_email”, “user_created", "referral_invited", "referrer_accepted", "membership_upgraded", "user_created_remind", "eshot_category" then "membership"
  end
end
```

### E-mail basis
The next step is to create an executive email file in **Ruby**.
(Here I continue to use the name “new_email” + "_mailer.rb", as it should be according to the documentation) for one letter or for a group of letters.

A few important points about this file:
1. the line `class NewEmailMailer < ApplicationMailer` says that `NewEmailMailer` needs to be read as `new_email_mailer.rb` and it inherits everything that is written in `ApplicationMailer` in `app/mailers/application_mailer.rb`.
2. `disable_roadie` - disable inline styles since **mjml** already has this feature and we don’t need another one;
3. `@_action_has_layout = false` - disables the primitive HTML structure and gives everything to **mjml**;
4. `@layout_name = “new_email”` - this is the place where you need to enter the name of a specific email template.


`front/app/mailers/front/new_email_mailer.rb` - _for a draft I usually duplicate a "mailer" with the least number of methods and other dependencies._

```rb
module Front
  class NewEmailMailer < ApplicationMailer
    …
    def something_new(user)
      disable_roadie
      @_action_has_layout = false
      @layout_name = “new_email”
      @user = user
        mail(to: user.email, from: from_field, subject: name_checking_subject)
      end
      …
    end
end
```

### Preview
Add instructions for compiling the email on localhost.

`app/mailers/mail_preview.rb`

``` rb
def eshots_category
  user = User.customer.first!
  user.profile.last_name = params["last_name"] || "Rich"
  Front::EshotsMailer.category(user)
end
```

### Markup
Now we can reuse the components
