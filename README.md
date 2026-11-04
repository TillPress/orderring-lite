# OrderRing Lite

**Ready-for-pickup SMS for WooCommerce**, using **your** Twilio, Vonage or Plivo account. WordPress event triggers and core SMS tools also work without WooCommerce.

You pay your selected SMS provider directly. OrderRing Lite adds no markup and requires no license key or Tillpress account. There are no license checks or telemetry; Tillpress is contacted only when you choose to send a support ticket.

- Choose Twilio, Vonage or Plivo for SMS, replies and delivery status
- Send SMS from the order screen
- Auto SMS when an order enters **Ready for Pickup** (or any status you map)
- Checkout consent checkbox (classic + block checkout)
- STOP / HELP / START keyword handling
- Optional Local Pickup filter and customer-time-zone quiet hours
- WordPress triggers for account registration, password reset, comments and Contact Form 7 submissions
- Compatible with WooCommerce HPOS

A paid [OrderRing](https://tillpress.com/orderring/) plugin (voice, WhatsApp, two-way chat, bulk reminders) is sold separately. It is a different plugin. Lite is complete and is never locked.

Author: [Tillpress](https://tillpress.com) (trade name of Alex Software Holdings LLC). Contact: info@tillpress.com.

Twilio and related logos are trademarks of Twilio Inc. or its affiliates. OrderRing is not affiliated with, endorsed, or sponsored by Twilio Inc.

## Install

Easiest: in wp-admin go to **Plugins → Add New**, search for **OrderRing Lite**, then install and activate. It is listed at [wordpress.org/plugins/orderring-lite](https://wordpress.org/plugins/orderring-lite/). Then open **OrderRing Lite** in the admin menu. Activate WooCommerce to use the order-screen, pickup and checkout features.

Installing from this repo instead? Extract GitHub's source archive, rename the plugin folder to `orderring-lite`, then re-zip that folder for upload or copy it into `wp-content/plugins/`. The WordPress.org ZIP is ready to upload.

Requirements: WordPress 6.2+ and PHP 7.4+. WooCommerce 7.0+ is required for order and checkout features; it is optional for core SMS and WordPress event triggers.

## Setup

### 1. Choose your SMS provider

Under **OrderRing Lite → Settings → SMS provider**, choose Twilio, Vonage or Plivo and enter that provider's credentials and sender. Vonage uses an API key, API secret and signature secret; Plivo uses an Auth ID and Auth Token. The settings screen shows each provider's incoming-message and delivery-status webhook URLs.

The walkthrough below uses Twilio. For the other providers, follow the fields and webhook instructions shown on the settings screen; [readme.txt](readme.txt) → External services describes each integration.

#### Twilio setup

Create a Twilio account at [twilio.com](https://www.twilio.com/). You need:

| Field | Where to find it |
|---|---|
| Account SID | Twilio Console home |
| Auth Token | Twilio Console home (reveal) |
| From Number | A Twilio SMS number in E.164 (`+12025551212`) |

Paste those on **OrderRing Lite → Settings**. Click **Test connection** before sending to a customer.

Optional: keep credentials out of the database by defining in `wp-config.php`:

```php
define( 'ORLT_ACCOUNT_SID', 'ACxxxxxxxx' );
define( 'ORLT_AUTH_TOKEN', 'your-token' );
define( 'ORLT_FROM_NUMBER', '+12025551212' );
```

Constants override the settings fields. The older `ORL_` names still work.

A **Twilio trial** works for a smoke test, but Twilio will only send to numbers you have verified in the Twilio Console. Upgrade the Twilio account itself when you text real customers. This plugin does not sell Twilio service.

### 2. Incoming SMS webhook (Twilio example)

On the settings screen, copy the **Incoming SMS webhook URL**.

In Twilio Console → your number → **Messaging → A message comes in**:

- Method: HTTP POST
- URL: the webhook from OrderRing Lite

Without the incoming webhook, the store cannot process those STOP replies. If you use Vonage or Plivo, configure the webhook URLs and signature credentials shown for that provider instead.

### 3. Ready for Pickup

Lite registers a **Ready for Pickup** order status. Map it on the settings screen (or point at an existing status). When an order enters that status, Lite can send the pickup SMS automatically if:

- Auto SMS is enabled
- The customer consented at checkout (if “require consent” is on)
- They have not texted STOP
- Optional: Local Pickup filter, if you turned that on

You can also send a one-off SMS from the order screen.

### 4. Sender registration

Follow your SMS provider's sender-registration instructions for your number and destination countries. For Twilio, manage registration in the Twilio Console. The plugin provides checkout consent, STOP/HELP/START handling and an optional SMS footer; sender registration is handled with your provider.

## Screenshots

![Settings](.wordpress-org/screenshot-1.png)

![Pickup template](.wordpress-org/screenshot-2.png)

![Send SMS from the order](.wordpress-org/screenshot-3.png)

![Test connection](.wordpress-org/screenshot-4.png)

## FAQ

### Do I need a Tillpress account or license key?

No. Lite needs no Tillpress account or license key. You bring your own SMS provider account. The only request to Tillpress is a support ticket you choose to submit with consent.

### Who pays for texts?

You do, on your selected provider's bill, at that provider's rates. Lite never holds a balance and never adds a per-text fee.

### How much does an SMS cost?

Your selected provider sets the price for the sending number and destination, including any sender-registration charges. Check that provider's current pricing before sending messages.

### What data leaves my site?

SMS requests go directly to your selected provider using its account credentials, the recipient number, your sender and the message body. Messages can be sent manually, by pickup automation or triggers, or as keyword replies; configured connection checks also contact the provider. Message content includes any merge-tag values you choose. Incoming replies and delivery reports reach your site's verified webhooks.

The optional support form contacts Tillpress only after you tick the consent box and press **Send ticket**. It sends your name, reply address, topic, subject, message and site URL, plus a system report if selected. The generated report lists versions, theme, active plugins and provider setup status without credentials or customer/order data. See [readme.txt](readme.txt) → External services for endpoints and privacy policies.

### What if I also install paid OrderRing?

Lite stays idle while OrderRing Pro is entitled to send, including during an active Pro trial. If Pro entitlement ends, an installed, activated and configured Lite can handle its own free SMS features even while Pro remains activated. Its provider settings, webhook setup, consent and opt-out rules still apply. Lite is a separate plugin and does not unlock Pro features.

The Lite settings screen offers **Copy settings from OrderRing Pro** for a manual transfer of supported settings and the STOP list, with a restorable backup of Lite's settings.

### Can I install from this GitHub repo with “Download ZIP”?

Extract the archive, rename the plugin folder to `orderring-lite`, then re-zip that folder or copy it into `wp-content/plugins/`. The simpler route is installing from WordPress.org.

### Where do I get help?

Open **OrderRing Lite → Help & demo**, use the [WordPress.org support forum](https://wordpress.org/support/plugin/orderring-lite/), or email **info@tillpress.com**. The optional support form uses the consent and data flow described above. Docs and the paid plugin: [tillpress.com/orderring](https://tillpress.com/orderring/).

## License

GPLv2 or later. See [LICENSE](LICENSE).
