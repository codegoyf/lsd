<h3 align="center">
	<img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/logos/exports/1544x1544_circle.png" width="100" alt="Logo"/><br/>
	<img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/misc/transparent.png" height="30" width="0px"/>
	Catppuccin for <a href="https://github.com/lsd-rs/lsd">LSD</a>
	<img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/misc/transparent.png" height="30" width="0px"/>
</h3>

<p align="center">
	<a href="https://github.com/catppuccin/template/stargazers"><img src="https://img.shields.io/github/stars/ruiiiijiiiiang/lsd?colorA=363a4f&colorB=b7bdf8&style=for-the-badge"></a>
	<a href="https://github.com/catppuccin/template/issues"><img src="https://img.shields.io/github/issues/ruiiiijiiiiang/lsd?colorA=363a4f&colorB=f5a97f&style=for-the-badge"></a>
	<a href="https://github.com/catppuccin/template/contributors"><img src="https://img.shields.io/github/contributors/ruiiiijiiiiang/lsd?colorA=363a4f&colorB=a6da95&style=for-the-badge"></a>
</p>

<p align="center">
	<img src="./assets/preview.webp"/>
</p>

## Previews

<details>
<summary>🌻 Latte</summary>
<img src="./assets/latte.webp"/>
</details>
<details>
<summary>🪴 Frappé</summary>
<img src="./assets/frappe.webp"/>
</details>
<details>
<summary>🌺 Macchiato</summary>
<img src="./assets/macchiato.webp"/>
</details>
<details>
<summary>🌿 Mocha</summary>
<img src="./assets/mocha.webp"/>
</details>

## Usage

**⚠️Make sure your LSD version is at least 1.1.0**

1. Download the flavor of your choice
2. Copy the `colors.yaml` file to [`$HOME/.config/lsd/`](https://github.com/lsd-rs/lsd?tab=readme-ov-file#configuration)
3. Update `$HOME/.config/lsd/config.yaml` (create one if it doesn't exist) to include

```
  color:
    theme: custom
```

### Switching automatically with your terminal's theme

Since lsd only reads a fixed `colors.yaml` filename and has no built-in
concept of multiple themes, switching flavors means overwriting that file
whenever your terminal's theme changes.

If you use [fish shell](https://fishshell.com) (≥ 4.0) with a terminal that
reports its background color (e.g. Ghostty, iTerm2, kitty, WezTerm), fish
exposes this as the `fish_terminal_color_theme` variable, which you can
react to with an `--on-variable` handler:

1. Save the flavors you want under `~/.config/lsd/`, e.g.
   `catppuccin-latte.yaml` and `catppuccin-macchiato.yaml`, instead of a
   single `colors.yaml`.
2. Add a function that copies the matching flavor into `colors.yaml`
   whenever the theme changes. This must live in `~/.config/fish/conf.d/`
   (not `~/.config/fish/functions/`), since `--on-variable` handlers need to
   be registered at shell startup rather than lazily autoloaded:

   ```fish
   # ~/.config/fish/conf.d/lsd_catppuccin.fish
   status is-interactive; or exit

   function __lsd_catppuccin_sync --on-variable fish_terminal_color_theme
       switch $fish_terminal_color_theme
           case light
               cp ~/.config/lsd/catppuccin-latte.yaml ~/.config/lsd/colors.yaml
           case dark
               cp ~/.config/lsd/catppuccin-macchiato.yaml ~/.config/lsd/colors.yaml
       end
   end

   __lsd_catppuccin_sync
   ```

> [!NOTE]
> `fish_terminal_color_theme` reflects your *terminal's* reported theme, not
> macOS/Windows/Linux directly, and is only populated once the first
> interactive prompt is shown. Pair it with a terminal that syncs its own
> theme to the system appearance (e.g. Ghostty's
> `theme = light:X,dark:Y` config) for a fully automatic light/dark switch.

## 💝 Thanks to

- [Rui](https://github.com/ruiiiijiiiiang)

&nbsp;

<p align="center">
	<img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/footers/gray0_ctp_on_line.svg?sanitize=true" />
</p>

<p align="center">
	Copyright &copy; 2021-present <a href="https://github.com/catppuccin" target="_blank">Catppuccin Org</a>
</p>

<p align="center">
	<a href="https://github.com/catppuccin/catppuccin/blob/main/LICENSE"><img src="https://img.shields.io/static/v1.svg?style=for-the-badge&label=License&message=MIT&logoColor=d9e0ee&colorA=363a4f&colorB=b7bdf8"/></a>
</p>
