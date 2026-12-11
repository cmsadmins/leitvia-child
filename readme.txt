=== Leitvia Child ===
Contributors: contexlabs
Requires at least: 7.1
Tested up to: 7.2
Requires PHP: 8.2
Stable tag: 1.0.7
License: GPL-2.0-or-later
License URI: https://www.gnu.org/licenses/gpl-2.0.html
Tags: blog, one-column, block-patterns, style-variations, translation-ready

Starter child theme for Leitvia, the place for patterns and templates written as files.

== Description ==

Leitvia Child is the official starter child theme of Leitvia for developers, agencies and AI agents. Work that lives in files, such as patterns, templates and template parts, goes here instead of into Leitvia, so a theme update never removes it. Agents that write theme files, for example with the WordPress skills wp-block-themes and wp-patterns, write into this theme only.

The child theme inherits everything from Leitvia: design tokens, style variations, templates, template parts and patterns. It adds no presets. Its functions.php loads the translations and, once it holds a rule, assets/css/site.css: the place to restyle existing patterns and block styles for one site. patterns/content-starter.php is an example to copy.

Requires the theme Leitvia. Leitvia Studio is optional; with it the agents and the Lab know the patterns of the child theme as well.

Leitvia supports the standards WordPress sets for AI agents and will keep supporting them: the skills of WordPress/agent-skills (https://github.com/WordPress/agent-skills), the Abilities API and the MCP Adapter. Blocks of your own do not belong in this theme: build them as a plugin from Leitvia Block Starter (https://github.com/cmsadmins/leitvia-block-starter), so content keeps them after a theme switch. The developer guide is at https://leitvia.com/docs/developers/.

== Rules ==

The rules of Leitvia apply to every file of the child theme:

* Only role presets: colors, font sizes, spacing, radius and shadows use the slugs of the contract of Leitvia (leitvia-contract.json in the parent theme), such as var:preset|color|ink or var:preset|spacing|m. No hex colors, no px values, no !important.
* CSS only in assets/css/site.css, see Site styles. A style every site would want belongs into Leitvia, not into the child theme.
* theme.json adds no presets. A new preset needs a role in the contract of Leitvia first; without it Studio, the Lab and the agents do not know it.
* Pattern files have a header with Title, Slug, Categories, Description and Keywords. The slug is leitvia-child/<area>-<name>, the file name is <area>-<name>.php, the area is one of hero, content, teaser, proof, cta, offer, header, footer or page. Texts are translatable with the text domain leitvia-child.
* Every pattern has an entry in leitvia-contract.json of this theme, with title and description word for word as in its header and its composition (tone, density, layout, weight, role, width). This file says "extends": "leitvia": Leitvia Studio adds the entries to the contract of Leitvia instead of replacing it. A pattern without an entry counts as unknown in the composition score of a page.
* In the Leitvia monorepo, npm run lint checks the patterns of the child theme with the same rules as those of Leitvia.

== Site styles ==

Before building a new pattern, restyle an existing one. assets/css/site.css is loaded on the front end after the styles of Leitvia and in the editor, only once it holds a rule. Rules for the file:

* Colors, font sizes and spacing through the role custom properties of Leitvia, such as var(--wp--preset--color--accent) or var(--wp--preset--spacing--l). No hex values, no !important, nothing from another host (npm run lint checks it in the Leitvia monorepo).
* Select by block style (.is-style-*), pattern class or block class, never by generated ids.
* Motion only inside @media (prefers-reduced-motion: no-preference). Keep the focus ring of Leitvia visible and every text at a contrast of at least 4.5:1.
* A rule every site would want belongs into Leitvia.

Code of one site goes into includes/: Leitvia Child loads every PHP file there, in the order of their names. A feature every site would want belongs into a plugin or into Leitvia.

== Installation ==

1. Install and keep Leitvia installed; the child theme uses it as parent theme.
2. In your WordPress admin, go to Appearance, Themes and click "Add New Theme", then "Upload Theme", and choose the zip file of the child theme.
3. Click "Install Now", then "Activate".
4. Go to Appearance, Editor to work with the templates, patterns and style variations of Leitvia; files of your own go into this theme.

== Switching themes ==

WordPress keeps the global styles and the templates and template parts edited in the Site Editor per theme. With Leitvia Studio active, a switch from Leitvia to Leitvia Child, or back, copies them to the new theme when it has none of its own yet: global styles with the active token set, edited templates and edited template parts. The originals stay, so switching back finds them unchanged, and nothing the new theme already has is overwritten. Navigation menus belong to no theme and stay as they are. Without Leitvia Studio, WordPress starts the new theme with the files of the themes only.

== Changelog ==

= 1.0.7 =
* Change: Version aligned with the release of Leitvia 1.2.76.

= 1.0.6 =
* Fix: The loader of includes/ follows the coding standards of WordPress.

= 1.0.5 =
* New: every PHP file of includes/ is loaded, the place for the code of one site.

= 1.0.4 =
* New: assets/css/site.css for the styles of one site. Leitvia Child loads it after the styles of Leitvia on the front end and in the editor, only once it holds a rule; the readme lists the rules under Site styles.

= 1.0.3 =
* As in Leitvia 1.2.48: the tag accessibility-ready is removed until the accessibility review of the directory.

= 1.0.2 =
* As in Leitvia 1.2.47: the readme has an Installation section, the theme ships languages/leitvia-child.pot for translators, and the license is declared as GPL-2.0-or-later.

= 1.0.1 =
* The readme names the block starter for blocks of your own and links the developer guide.

= 1.0.0 =
* First release: child theme of Leitvia with an example pattern and a contract that extends the contract of Leitvia.

== Copyright ==

Leitvia Child WordPress Theme, (C) 2026 Patrick Schlesinger, CMS ADMINS.
Leitvia Child is distributed under the terms of the GNU GPL.

== Resources ==

= Screenshot =

screenshot.png shows the parent theme Leitvia with its own demo content and the images from its assets/images, created by Patrick Schlesinger, CMS ADMINS, licensed under GPLv2 or later.
