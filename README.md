# NYDLA Custom

A responsive WordPress theme for a distance learning community. I built the page templates, navigation and editable homepage sections using PHP, Gutenberg, CSS and JavaScript.

[Preview the theme](https://chigoziee153-beep.github.io/My-wordpress-theme/) · [Download the installable ZIP](https://chigoziee153-beep.github.io/My-wordpress-theme/nydla-custom.zip) · [Release notes](CHANGELOG.md)

This earlier version of the NYDLA theme is shared with permission for portfolio review. The current production site may differ.

![NYDLA homepage with the main navigation and distance learning introduction](Screenshots/Screenshot%20%28782%29.png)

[View the About page screenshot](Screenshots/Screenshot%20%28783%29.png)

## Try the theme

Open the preview and select **Launch WordPress demo**. WordPress Playground loads a fresh site in your browser. The original site's content, menus and uploaded media are separate from the theme.

To test on your own WordPress installation, use WordPress 6.2+ and PHP 7.4+.

1. Download the installable `nydla-custom.zip` above and leave it compressed.
2. Go to **Appearance → Themes → Add New Theme → Upload Theme**.
3. Select the ZIP, install it and activate **NYDLA Custom** on a test site.
4. For an editable block homepage, review **Tools → NYDLA Home Setup**. Back up any existing Home page first. After importing, open **Pages → Home** to edit the sections.

## How the homepage works

The theme can display its default homepage immediately after activation. An editor can then import the sections into Gutenberg and change their content without rebuilding the layout. Pages edited with Elementor follow a separate rendering path. Elementor is optional.

| Area | Implementation |
| --- | --- |
| Homepage rendering | [front-page.php](front-page.php) chooses between the theme layout and edited content. |
| Block editing | [Home blocks](inc/home-blocks.php) register sections and handle the optional import. [Editor controls](assets/js/home-blocks.js) expose their fields. |
| Navigation | [Header](header.php), [mega menu](inc/mega-menu.php) and [navigation script](assets/js/navigation.js) handle the menu across screen sizes. |
| Visual design | [Theme settings](theme.json), [site styles](assets/css/main.css) and [editor styles](assets/css/editor.css) define the presentation. |

## Review checklist

- Open the homepage at phone and desktop widths. Check that the navigation can be opened and closed with a keyboard.
- Change a heading in the imported Home page and compare the editor with the public page.
- If using Elementor, compare its Full Width and Canvas layouts using the [compatibility notes](ELEMENTOR-COMPATIBILITY.md).

The preview downloads [the packaged theme](docs/nydla-custom.zip). When changing the PHP or assets, rebuild that archive from the theme files and keep the `docs` folder outside it.

[Maduba Chigozie Emmanuel](https://chigozieportfolio.com.ng/) · [Discuss a WordPress project](https://chigozieportfolio.com.ng/contact/)
