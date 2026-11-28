---
layout: default
title: Privacy Policy
permalink: /privacy-policy/
---
# Privacy Policy – Texto AI Care

Texto AI Care is a WordPress plugin by Texan Agency (https://texan.agency/). This page explains what data the plugin sends to services we run, and when.

## 1. Nothing is sent until you use a feature
Monitoring, security scans, SEO tools and Safe Updates run on your own site and send nothing to us.

## 2. AI features (chat, error explainer, SEO text, post and product drafts)
When you use them, the plugin sends to our AI gateway (hosted on Cloudflare Workers): the last chat messages you typed, the title and an excerpt of the post, product or term you asked about, a redacted excerpt of your PHP error log (error explainer only), basic site context (WordPress and PHP version, theme name, whether WooCommerce is active) and your site address. The gateway forwards the request to the Google Gemini API. We keep only a per-site daily request counter. We do not store your messages.

## 3. Performance (PageSpeed) scan
We send your site address and device type (desktop or mobile) to our PageSpeed gateway, which calls Google PageSpeed Insights. Results are cached for a short time.

## 4. Human support chat
Only when you ask for a human: your messages in that conversation, your WordPress user name and email, your site address, WordPress, PHP, theme and plugin versions, and the names of your active plugins are sent to our support relay and delivered to our team through Telegram. Conversations are kept for 7 days and then deleted.

## 5. WordPress.org
The integrity check downloads official file checksums from WordPress.org. Only plugin name and version are sent.

## 6. Optional services you switch on yourself
WPScan, Telegram Bot API, Twilio, or your own Google or Anthropic key. These are contacted only if you enter credentials in Settings, and then data goes directly to that provider under its own policy.

## 7. Third parties
Google (https://policies.google.com/privacy), Cloudflare (https://www.cloudflare.com/privacypolicy/), Telegram (https://telegram.org/privacy).

## 8. Your choices
Do not use the AI, PageSpeed or support features and nothing is sent. You can deactivate or delete the plugin at any time; deleting it removes its settings and logs from your site.

## 9. Contact
Questions or deletion requests: mytexanagency@gmail.com

Last updated: 28 November 2026
