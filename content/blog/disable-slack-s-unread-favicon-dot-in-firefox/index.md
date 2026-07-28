---
date: '2026-07-27T22:17:21+02:00'
title: 'Disable Slack’s Unread Favicon Dot in Firefox'
authors:
  - name: 'Fabien Dubosson'
    image: '/images/fabiendubosson.jpg'
summary: A small Firefox userChrome.css override to stop Slack’s changing favicon and pinned-tab notification dot from distracting you with unread messages.
---

I use Slack as a [web application](https://app.slack.com/client/) in Firefox instead of using the [official desktop application](https://slack.com/downloads/). I won't go into detail about why, but the main reason is that I use [Firefox Multi-Account Containers](https://addons.mozilla.org/en-US/firefox/addon/multi-account-containers/), and I want links in Slack to open in a specific browser container, which is not possible from the Slack desktop application.

One feature of the Slack web application that I particularly dislike is its dynamic favicon: a dot appears when there are unread messages, and it turns red for mentions or other higher-priority notifications.

|Normal|Unread|Highlight|
|:---:|:---:|:---:|
|![Normal](slack-normal.webp)|![Unread](slack-unread.webp)|![Highlight](slack-mention.webp)|
|No unread messages|Unread messages|Mentions or higher-priority notifications|

While these indicators may seem convenient at first, they are distracting when you are trying to focus. And because Slack sits in my web browser, they are constantly visible on screen.

<figure>
  <img src="firefox-original.webp" alt="Pinned Slack tab showing unread and attention indicators." loading="lazy">
  <figcaption>The red dot favicon showing unread mentions in Slack. Don't you want to click on that pinned tab?</figcaption>
</figure>

Slack allows you to pause notifications easily, but doing so does not prevent the red dot favicon indicator from appearing whenever there are unread messages.

I finally found a solution to get rid of it in Firefox in an elegant way, without requiring any extra add-ons.

First, you need to enable `toolkit.legacyUserProfileCustomizations.stylesheets` in `about:config`. This allows for [advanced Firefox UI customisation](https://support.mozilla.org/en-US/kb/firefox-advanced-customization-and-configuration) through CSS.

Then, you need to add a CSS override to replace the web application's dynamic favicon with a static one. To do this, you need to create a new `chrome/userChrome.css` file in Firefox's profile root folder (you can find this in `about:profiles`), if it does not already exist, and add the following content:

```css
/* Prevent Slack's changing favicon */
.tabbrowser-tab[pinned][label*="Slack"] .tab-icon-image {
    content: url("https://app.slack.com/favicon.ico") !important;
}

/* Also remove Firefox's separate pinned-tab attention indicator */
.tabbrowser-tab[pinned][label*="Slack"] .tab-content[titlechanged] {
    background-image: none !important;
}
```

The second rule removes the blue notification dot that Firefox shows on top of pinned tabs when their titles change. It is visible in the screenshot above, but for the Slack web application, that is only an issue when opening the browser, not for new notifications.

> [!NOTE]
> If you do not use a pinned tab for Slack, remove the `[pinned]` selectors from both rules above. Also, `userChrome.css` is an unsupported Firefox customisation mechanism, so Firefox updates may change the internal UI structure and cause these rules to stop working. The override also relies on Slack continuing to expose its standard favicon at `https://app.slack.com/favicon.ico`; if that URL changes or disappears, you will need to update the rule.

Finally, restart Firefox and... voilà.

<figure>
  <img src="firefox-fixed.webp" alt="Pinned Slack tab without the unread dot." loading="lazy">
  <figcaption>Believe it or not, I have unread Slack messages here 🥳</figcaption>
</figure>

Sadly, it is not possible to toggle this override dynamically. Personally, I prefer the fine-grained control of the pop-up notifications anyway, so I'm fine living permanently without the red dot favicon indicator.
