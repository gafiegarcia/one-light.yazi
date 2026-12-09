# One Light

Yazi's default UI in the One Light palette (One Light terminal colors, tuned for readability), with matching [One Light](https://github.com/zed-industries/zed/tree/main/assets/themes/one) syntax highlighting ported from Zed.

- **UI:** Yazi's default light theme, recolored: every color pinned to a One Light hex value instead of your terminal's ANSI palette. The status bar pills always have an explicit text color, so the mode label stays readable in any terminal (e.g. `NOR` is `#FAFAFA` on `#2F5AF3`, 5.2:1).
- **Syntax:** a best-effort port of Zed's One Light syntax colors onto TextMate scopes. Yazi highlights code with syntect (the same engine and syntax definitions as `bat`), not Zed's tree-sitter, so some tokens can be scoped differently.
  - **Includes my personal deliberate override:** attributes (e.g. `onSubmit=` in JSX, `href=` in HTML) use One Light's property red `#D3604F` instead of the stock `#5C78E2`, which is the same blue as tags and leaves no separation between a tag and its attributes.
  - Markdown headings are bold and italics are italic.

## 👀 Preview

<img src="preview.png" width="600" />

## 🎨 Installation

```sh
ya pkg add gafiegarcia/one-light
```

## ⚙️ Usage

To set it as your light flavor, change the content of your `theme.toml` to:

```toml
[flavor]
light = "one-light"
```

Make sure your `theme.toml` doesn't contain anything other than `[flavor]`, unless you want to override certain styles of this flavor.

See the [Yazi flavor documentation](https://yazi-rs.github.io/docs/flavors/overview) for more details.

Pairs well with [draculaplus-onedark](https://github.com/gafiegarcia/draculaplus-onedark.yazi) as the dark flavor.

## 📜 License

The flavor is MIT-licensed, and the included tmTheme is also MIT-licensed (colors from the One theme by GitHub Inc., as shipped in Zed).

Check the [LICENSE](LICENSE) and [LICENSE-tmtheme](LICENSE-tmtheme) file for more details.
