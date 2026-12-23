![Smart Cookie Consent for Joomla by JoomTheme Extensions](docs/images/smart-cookie-consent.png)

<p align="center">
  <strong><a href="https://github.com/JoomTheme-Extensions/SmartCookieConsent/releases/download/v1.2.0/plg_system_cookienotice_1.2.0.zip">Download v1.2.0 ZIP</a></strong> &nbsp; · &nbsp;
  <a href="#installation">Installation</a> &nbsp; · &nbsp;
  <a href="https://github.com/JoomTheme-Extensions/SmartCookieConsent/releases/tag/v1.2.0">Release notes</a> &nbsp; · &nbsp;
  <a href="https://github.com/JoomTheme-Extensions/SmartCookieConsent/issues">Support</a>
</p>

<p align="center">Joomla 6.2.2+ &nbsp; · &nbsp; PHP 8.3+ &nbsp; · &nbsp; GPL-3.0-or-later</p>

**Smart Cookie Consent** gives Joomla visitors three choices on the first screen. They can accept all optional cookies, reject them all, or choose by category. Optional services you connect to the plugin stay off until the visitor opts in.

## What visitors see

![Cookie banner with equally prominent Reject all and Accept all buttons and a Manage preferences option](docs/images/banner.png)

Visitors can reopen their choices at any time using the floating cookie button or a link in your site footer. Necessary cookies stay active. Preferences, analytics and marketing start switched off.

<details>
<summary><strong>View the cookie preferences dialog</strong></summary>

<p align="center"><img src="docs/images/preferences.png" width="650" alt="Cookie preferences dialog with three optional categories switched off"></p>

</details>

## Built for Joomla

| Feature | What you can do |
| --- | --- |
| Multilingual sites | Use English, Turkish, German or French. Set a policy URL for each language and a fallback for everyone else. |
| Layout and accessibility | Position the banner and settings button, adjust offsets and add custom CSS. The dialog supports keyboard navigation and reduced motion. |
| Consent changes | Configure cookie cleanup when visitors withdraw consent. Increase the consent revision to ask again when your purposes change. |
| Native integration | Use Joomla’s Web Asset Manager and layout system without adding an external JavaScript library. |

## Installation

1. Download **[plg_system_cookienotice_1.2.0.zip](https://github.com/JoomTheme-Extensions/SmartCookieConsent/releases/download/v1.2.0/plg_system_cookienotice_1.2.0.zip)**. GitHub’s automatic source archives are not Joomla installation packages.
2. In Joomla Administrator, open **System → Install → Extensions** and upload the ZIP.
3. Go to **System → Manage → Plugins** and open **System - Smart Cookie Consent**.
4. Set your policy URL and connect optional services as shown below. Enable the plugin and save.
5. Test the site in a clean browser profile before going live.

<details>
<summary>Verify the v1.2.0 installation ZIP with SHA-256</summary>

```text
75ab938bf5f093c17bf82d3220ce51d8706fc48982142dfd580971d1b2d54d50
```

</details>

## Connect optional services

**Using the administrator panel** — Move each optional script into the matching **Preferences**, **Analytics** or **Marketing** snippet field. Remove the original copy from your template or extension so it cannot run twice or load before consent.

**Using a template override** — If you prefer to keep the markup in your template, replace the original tags with annotated versions. Substitute your own URLs in this example.

```html
<script type="text/plain"
        data-cookie-category="analytics"
        data-cookie-src="/media/site/analytics.js"></script>

<iframe title="Product video"
        data-cookie-category="marketing"
        data-cookie-src="https://example.com/embed"></iframe>
```

Keep the URL in `data-cookie-src` only. A regular `src` can trigger a request before the visitor makes a choice.

### Add a settings button to your footer

```html
<button type="button" data-jt-cookie-settings>Cookie settings</button>
```

Keep this button visible on every page if you disable the floating button.

## Before you go live

Open the browser’s **Network** panel in a fresh session and check each step.

| Visitor action | Expected result |
| --- | --- |
| Open the site and wait | No requests to managed optional services. |
| Choose **Reject all** and refresh | Optional services remain inactive. |
| Enable only **Analytics** | Analytics can load. Marketing and preferences remain inactive. |
| Reopen settings, withdraw analytics consent and reload | Analytics stays off. Check that configured cleanup rules removed the targeted cookies. |

> [!IMPORTANT]
> Smart Cookie Consent only controls services you connect to it. Review scripts, embeds and cookies added by other extensions or your template. A consent banner alone cannot guarantee GDPR or ePrivacy compliance.

---

Maintained by **[JoomTheme Extensions](https://github.com/JoomTheme-Extensions)** · [Joomla! Türkiye](https://joomlatr.org/) · [Report an issue](https://github.com/JoomTheme-Extensions/SmartCookieConsent/issues) · [License](LICENSE)
