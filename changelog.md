# Changelog
## Version 1.0.0 released December 15, 2022

- Everything is new!

## Version 1.1.0 released March 30, 2023
- Add `data-cookieconsent="marketing" data-cookieblock-src` attributes in markup.

## Version 1.1.1 released May 21, 2024
- Add `meom_cookiebot_placeholder_text` filter for changing the placeholder text.

## Version 1.2.0 (unreleased)
- Fix the placeholder staying visible after accepting marketing cookies. Cookiebot's `cookieconsent-optout-marketing` class is now on a wrapper element and `wp-block-embed__cookiebot-message` on the message inside it, so theme styles for the message no longer override Cookiebot's `display: none`.
- Markup change: check custom CSS that expects both classes on the same element or uses a child selector on `.wp-block-embed__cookiebot-message`.
