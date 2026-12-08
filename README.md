![cardstock](logo.svg)

<p align="center">
  A CSS theme for Obsidian!
</p>

---

![screenshot](screenshot.png)

## To use

Install the theme, and the recommended fonts.

There are some font defaults that will work out of the box, but I recommend you install these fonts (for free!) for the full intended theme design:

- [Source Serif](https://fonts.google.com/specimen/Source+Serif+4)
- [DM Sans](https://fonts.google.com/specimen/DM+Sans)

For the theme itself, you have three options:

### In Obsidian itself

- Open Obsidian Settings
- Go to Appearance and click `Manage`
- Under community themes search for "cardstock" and click `Use`

### From the Obsidian themes website

Go to the theme directly from the [Obsidian Themes website](https://community.obsidian.md/themes/cardstock) and click "Add to Obsidian", and it'll open up your installed app to the theme.

### Manually from this repository

You can clone this repository into your `.obsidian/themes` folder in your vault.

## Development and cutting a new release

Update the `theme.css` file directly.

When we make a new release, we should bump the version in `manifest.json` and include any `theme.css` updates in the commit.

Push a tag for that commit that matches the manifest version exactly. For example, for version `2.0.7`:

```sh
git tag -a 2.0.7 -m "2.0.7"
git push origin 2.0.7
```

To request a review after cutting, select **Check for new releases** in the [Obsidian entry dashboard](https://community.obsidian.md/account/themes/cardstock).
