# karazuri extras

[karazuri](https://github.com/karazuri/palette) themes for coding agents, terminals, editors, command-line tools, Linux desktops, and apps such as Raycast, Spotify and Discord.

[View the palette](https://karazuri.github.io/palette/)

## Variants

| Variant | Appearance | Background | Description |
|---|---|---|---|
| `umi` | Dark | `#1A1A22` | Sea. Cool blue-gray background. |
| `yoru` | Dark | `#161514` | Night. Darker and warmer than `umi`. |
| `kami` | Light | `#D2CCBC` | Paper. Warm background at about 60% brightness. |

![karazuri umi palette preview](https://raw.githubusercontent.com/karazuri/palette/main/assets/umi.svg)

![karazuri yoru palette preview](https://raw.githubusercontent.com/karazuri/palette/main/assets/yoru.svg)

![karazuri kami palette preview](https://raw.githubusercontent.com/karazuri/palette/main/assets/kami.svg)

### ANSI colors

| Index | Color | `umi` | `yoru` | `kami` |
|---|---|---|---|---|
| 0 | Black | `#14141B` | `#0F0F0E` | `#292830` |
| 1 | Red | `#E8707E` | `#D9787F` | `#892D38` |
| 2 | Green | `#A3C97A` | `#A3B58A` | `#36561D` |
| 3 | Yellow | `#D6B77A` | `#C4AE84` | `#604E22` |
| 4 | Blue | `#82A8E8` | `#8BA4C7` | `#2B497A` |
| 5 | Magenta | `#C4A8F5` | `#B8A3D6` | `#523B83` |
| 6 | Cyan | `#7FC4B4` | `#8FB8AA` | `#22564D` |
| 7 | White | `#C8C093` | `#B5B0A3` | `#CAC3B1` |
| 8 | Bright black | `#ABAAA4` | `#A09A8F` | `#4B4943` |
| 9 | Bright red | `#F2616E` | `#E0616A` | `#981F2E` |
| 10 | Bright green | `#8FB573` | `#94AD7E` | `#34611E` |
| 11 | Bright yellow | `#E8C88A` | `#D9BE8C` | `#674B0F` |
| 12 | Bright blue | `#6FB5D6` | `#79A8C6` | `#20547A` |
| 13 | Bright magenta | `#B8B4D0` | `#BDB3C6` | `#514967` |
| 14 | Bright cyan | `#9ED6D8` | `#9EC3C2` | `#235367` |
| 15 | Bright white | `#E2DCC5` | `#D2CDBF` | `#C8C2B0` |

## How to use

Run the shell commands from the root of the extras repository. The examples use `umi`. Substitute `yoru` or `kami` to use another variant.

### OpenCode

For OpenCode 1.x, install the JSON files from `opencode/`. For the 2.x CLI, use `opencode/v2/`. Use one set per installation because the filenames are the same.

```sh
mkdir -p ~/.config/opencode/themes
cp opencode/karazuri-{umi,yoru,kami}.json ~/.config/opencode/themes/
```

Restart OpenCode and run `/themes` to select `karazuri-umi`, `karazuri-yoru`, or `karazuri-kami`. Each file keeps its own appearance. [OpenCode themes](https://opencode.ai/docs/cli/theme/)

### Codex CLI

Install the TextMate themes into the `themes` directory under `CODEX_HOME`.

```sh
mkdir -p "${CODEX_HOME:-$HOME/.codex}/themes"
cp tmtheme/*.tmTheme "${CODEX_HOME:-$HOME/.codex}/themes/"
```

Run `/theme` to select a karazuri variant. Codex uses it to highlight code and diffs. To match the rest of the session, set your terminal to the same karazuri variant. [Codex CLI themes](https://learn.chatgpt.com/docs/cli-customization#syntax-highlighting-and-themes)

### Claude Code

```sh
mkdir -p ~/.claude/themes
cp claude-code/karazuri-{umi,yoru,kami}.json ~/.claude/themes/
```

Run `/theme` to select a karazuri variant. If you just created the directory, restart Claude Code first. This themes Claude Code's interface colors. Set the same variant in your terminal for the background and to match ANSI output. [Claude Code custom themes](https://code.claude.com/docs/en/terminal-config#create-a-custom-theme)

### Pi

```sh
mkdir -p "${PI_CODING_AGENT_DIR:-$HOME/.pi/agent}/themes"
cp pi/karazuri-{umi,yoru,kami}.json "${PI_CODING_AGENT_DIR:-$HOME/.pi/agent}/themes/"
```

Restart Pi or run `/reload`, then open **Theme** in `/settings` and select a karazuri variant. Use the matching terminal palette for the session background. [Pi themes](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/themes.md)

### Windows Terminal

From PowerShell, install the fragment containing all three schemes.

```powershell
$karazuriFragments = Join-Path $env:LOCALAPPDATA 'Microsoft\Windows Terminal\Fragments\karazuri'
New-Item -ItemType Directory -Force $karazuriFragments | Out-Null
Copy-Item windows-terminal/karazuri.json $karazuriFragments
```

Restart Windows Terminal and set **Color scheme** under a profile's **Appearance** settings. [Windows Terminal fragments](https://learn.microsoft.com/en-us/windows/terminal/json-fragment-extensions)

### JetBrains IDEs

In a JetBrains IDE based on IntelliJ Platform 2024.3 or later, open **Settings → Plugins**, open the gear menu, and choose **Install Plugin from Disk…**. Select [`karazuri.jar`](jetbrains/karazuri.jar) and restart if prompted. Choose a karazuri variant under **Appearance & Behavior → Appearance → Theme**. The plugin includes the UI theme and its linked editor color scheme for each variant. [JetBrains plugin installation](https://www.jetbrains.com/help/idea/managing-plugins.html#install_plugin_from_disk)

### Ghostty

```sh
mkdir -p ~/.config/ghostty/themes
cp ghostty/karazuri-{umi,yoru,kami} ~/.config/ghostty/themes/
```

Set `theme = karazuri-umi` in your Ghostty config for a fixed theme. To follow the system appearance, use this setting instead.

```ini
theme = light:karazuri-kami,dark:karazuri-umi
```

### kitty

```sh
mkdir -p ~/.config/kitty
cp kitty/karazuri-umi.conf ~/.config/kitty/
```

Add this line to `kitty.conf`.

```conf
include karazuri-umi.conf
```

To follow the system appearance in kitty 0.38 or later, install the [automatic theme files](https://sw.kovidgoyal.net/kitty/kittens/themes/#change-color-themes-automatically-when-the-os-switches-between-light-and-dark) and restart kitty.

```sh
mkdir -p ~/.config/kitty
cp kitty/karazuri-umi.conf ~/.config/kitty/dark-theme.auto.conf
cp kitty/karazuri-kami.conf ~/.config/kitty/light-theme.auto.conf
cp kitty/karazuri-kami.conf ~/.config/kitty/no-preference-theme.auto.conf
```

### WezTerm

```sh
mkdir -p ~/.config/wezterm/colors
cp wezterm/karazuri-{umi,yoru,kami}.toml ~/.config/wezterm/colors/
```

Set `config.color_scheme = "karazuri Umi"` in your Lua config for a fixed theme. To [follow the system appearance](https://wezterm.org/config/lua/window/get_appearance.html), add this before your config's return statement.

```lua
local wezterm = require("wezterm")
wezterm.on("window-config-reloaded", function(window)
  local scheme = "karazuri Kami"
  if window:get_appearance():find("Dark") then
    scheme = "karazuri Umi"
  end

  local overrides = window:get_config_overrides() or {}
  if overrides.color_scheme ~= scheme then
    overrides.color_scheme = scheme
    window:set_config_overrides(overrides)
  end
end)
```

### Alacritty

```sh
mkdir -p ~/.config/alacritty
cp alacritty/karazuri-umi.toml ~/.config/alacritty/
```

Add the theme to the `import` list in `alacritty.toml`.

```toml
[general]
import = ["~/.config/alacritty/karazuri-umi.toml"]
```

### iTerm2

```sh
open iterm2/karazuri-umi.itermcolors
```

You can also import the file from **Settings > Profiles > Colors > Color Presets > Import**. Select `karazuri-umi` from Color Presets after importing it. To follow the system appearance, import `iterm2/karazuri-kami.itermcolors` as well and enable **Use separate colors for light and dark mode**. Use the **Editing** control to select `karazuri-kami` for light mode and `karazuri-umi` for dark mode. [iTerm2 color settings](https://iterm2.com/documentation-preferences-profiles-colors.html)

### Terminal.app

```sh
open terminal-app/karazuri-umi.terminal
```

Terminal imports the profile and opens a window that uses it. To make it the default, open **Terminal → Settings → Profiles**, select **karazuri Umi**, and click **Default**. Terminal.app can't switch profiles when the system appearance changes, so import `karazuri-kami.terminal` as well if you want to switch by hand.

### Warp

On macOS:

```sh
mkdir -p ~/.warp/themes
cp warp/karazuri_*.yaml ~/.warp/themes/
```

On Linux:

```sh
mkdir -p "${XDG_DATA_HOME:-$HOME/.local/share}/warp-terminal/themes"
cp warp/karazuri_*.yaml "${XDG_DATA_HOME:-$HOME/.local/share}/warp-terminal/themes/"
```

Open **Settings → Appearance → Themes** and select a karazuri theme. To follow the system appearance, turn on **Sync with OS** and pick **karazuri Kami** for light and **karazuri Umi** for dark. [Warp custom themes](https://docs.warp.dev/terminal/appearance/custom-themes)

### Rio

```sh
mkdir -p ~/.config/rio/themes
cp rio/karazuri-{umi,yoru,kami}.toml ~/.config/rio/themes/
```

Set `theme = "karazuri-umi"` in `~/.config/rio/config.toml` for a fixed theme. To follow the system appearance, use this instead.

```toml
[adaptive-theme]
light = "karazuri-kami"
dark = "karazuri-umi"
```

### foot

Each file holds a dark and a light theme. `karazuri.ini` uses Umi in dark mode and Kami in light mode, `karazuri-yoru.ini` uses Yoru and Kami, and `karazuri-umi.ini` and `karazuri-kami.ini` use one variant for both.

```sh
mkdir -p ~/.config/foot
cp foot/karazuri.ini ~/.config/foot/
```

Add this line to the top of `~/.config/foot/foot.ini`, outside any section.

```ini
include=~/.config/foot/karazuri.ini
```

foot uses the dark theme by default. Set `initial-color-theme=light` in the `[main]` section to start in Kami, and press the key bound to `color-theme-toggle` to switch. The files use the `[colors-dark]` and `[colors-light]` sections from foot 1.24. For an older foot, copy the dark section of the file you want into your config and rename it to `[colors]`.

### Ptyxis

Each palette holds a dark and a light theme, and Ptyxis switches between them with the system style. `karazuri.palette` uses Umi in dark mode and Kami in light mode, and `karazuri-yoru.palette` uses Yoru and Kami.

```sh
mkdir -p ~/.local/share/org.gnome.Ptyxis/palettes
cp ptyxis/*.palette ~/.local/share/org.gnome.Ptyxis/palettes/
```

Restart Ptyxis, open **Preferences → Appearance** and choose a karazuri palette.

### GNOME Terminal

Each script adds a profile with the variant's colors, or updates the profile if you ran it before.

```sh
sh gnome-terminal/karazuri-umi.sh
```

Open **Preferences**, select the **karazuri Umi** profile, and set it as the default from its menu.

### Konsole

```sh
mkdir -p ~/.local/share/konsole
cp konsole/karazuri-{umi,yoru,kami}.colorscheme ~/.local/share/konsole/
```

Open **Settings → Edit Current Profile → Appearance** and choose a karazuri color scheme.

### Helix

```sh
mkdir -p ~/.config/helix/themes
cp helix/karazuri_umi.toml ~/.config/helix/themes/
```

Helix uses the theme selected in `~/.config/helix/config.toml`. Change it manually when you want to switch variants.

```toml
theme = "karazuri_umi"
```

### tmux

```sh
mkdir -p ~/.config/tmux
cp tmux/karazuri-umi.tmux ~/.config/tmux/
```

Add this line to `~/.tmux.conf` or your active tmux config. The theme sets colors and preserves your status-line content.

```tmux
source-file ~/.config/tmux/karazuri-umi.tmux
```

### fzf

```sh
mkdir -p ~/.config/fzf
cp fzf/karazuri-umi.sh ~/.config/fzf/
```

Add this line to your shell config. It appends a `--color` option to `FZF_DEFAULT_OPTS`.

```sh
source ~/.config/fzf/karazuri-umi.sh
```

### bat

```sh
mkdir -p "$(bat --config-dir)/themes"
cp tmtheme/*.tmTheme "$(bat --config-dir)/themes/"
bat cache --build
bat --theme=karazuri-umi README.md
```

### Sublime Text

On macOS, copy the theme into your user packages directory.

```sh
cp tmtheme/karazuri-umi.tmTheme "$HOME/Library/Application Support/Sublime Text/Packages/User/"
```

On other platforms, use **Preferences > Browse Packages** to locate the `User` directory and copy `tmtheme/karazuri-umi.tmTheme` there. Select the theme with **UI: Select Color Scheme** from the Command Palette.

### delta

Install the bat themes first. Delta loads custom syntax themes from the bat cache. [Delta theme documentation](https://dandavison.github.io/delta/supported-languages-and-themes.html)

```sh
mkdir -p ~/.config/delta
cp delta/karazuri.gitconfig ~/.config/delta/
```

Add the include and feature selection to `~/.gitconfig`.

```ini
[include]
    path = ~/.config/delta/karazuri.gitconfig
[delta]
    features = karazuri-umi
```

### zellij

```sh
mkdir -p ~/.config/zellij/themes
cp zellij/karazuri-{umi,yoru,kami}.kdl ~/.config/zellij/themes/
```

Add this line to `~/.config/zellij/config.kdl`.

```kdl
theme "karazuri-umi"
```

### fish

Each theme holds a dark and a light variant, and fish picks one from your terminal's background color. `karazuri` uses Umi in dark mode and Kami in light mode, and `karazuri-yoru` uses Yoru and Kami.

```sh
mkdir -p ~/.config/fish/themes
cp fish/*.theme ~/.config/fish/themes/
fish -c 'fish_config theme choose karazuri'
```

To keep the theme in new sessions, run `fish_config theme save karazuri`, or add `fish_config theme choose karazuri` to `config.fish`.

### Starship

`starship/karazuri.toml` defines a palette for each variant. The standard color names map to the karazuri terminal colors, so modules keep their default styles in karazuri colors. Each palette role, such as `func` or `keyword`, is also available as a color name.

```sh
cat starship/karazuri.toml >> ~/.config/starship.toml
```

Then select a palette at the top level of `starship.toml`, before any `[module]` table.

```toml
palette = "karazuri_umi"
```

### lazygit

lazygit merges config files listed in `LG_CONFIG_FILE`, so you can keep the theme in its own file.

```sh
mkdir -p ~/.config/lazygit
cp lazygit/karazuri-umi.yml ~/.config/lazygit/
```

Add this to your shell config. On macOS, lazygit's default config is in `~/Library/Application Support/lazygit/config.yml`, so use that path for the first file if that's where yours is.

```sh
export LG_CONFIG_FILE="$HOME/.config/lazygit/config.yml,$HOME/.config/lazygit/karazuri-umi.yml"
```

You can also paste the contents of the file into your own `config.yml`.

### Yazi

Each variant is a Yazi flavor.

```sh
mkdir -p ~/.config/yazi/flavors
cp -R yazi/karazuri-{umi,yoru,kami}.yazi ~/.config/yazi/flavors/
```

Add this to `~/.config/yazi/theme.toml`. Yazi uses the light flavor when your terminal has a light background.

```toml
[flavor]
dark = "karazuri-umi"
light = "karazuri-kami"
```

The flavors include a TextMate theme for Yazi's code previews.

### btop

```sh
mkdir -p ~/.config/btop/themes
cp btop/karazuri-{umi,yoru,kami}.theme ~/.config/btop/themes/
```

Press `Esc` in btop, open **Options**, and choose a karazuri **Color theme**. Or set `color_theme = "karazuri-umi"` in `~/.config/btop/btop.conf`. Set `theme_background = false` to use your terminal's background.

### k9s

```sh
mkdir -p "${XDG_CONFIG_HOME:-$HOME/.config}/k9s/skins"
cp k9s/karazuri-{umi,yoru,kami}.yaml "${XDG_CONFIG_HOME:-$HOME/.config}/k9s/skins/"
```

Set the skin in the `ui` section of k9s's `config.yaml`. Run `k9s info` to find the config directory. On macOS it is in `~/Library/Application Support/k9s` unless you set `XDG_CONFIG_HOME`.

```yaml
k9s:
  ui:
    skin: karazuri-umi
```

### vivid

[vivid](https://github.com/sharkdp/vivid) generates an `LS_COLORS` value, which `ls`, `eza`, `fd`, `tree` and shell completion use to color file names by type.

```sh
mkdir -p ~/.config/vivid/themes
cp vivid/karazuri-{umi,yoru,kami}.yml ~/.config/vivid/themes/
```

Add this to your shell config.

```sh
export LS_COLORS="$(vivid generate karazuri-umi)"
```

### Hyprland

```sh
mkdir -p ~/.config/hypr
cp hyprland/karazuri-umi.conf ~/.config/hypr/
```

Add this line to `hyprland.conf`. The file sets window borders, group colors and the background color. It also defines a `$karazuri_<role>` variable for each palette role, such as `$karazuri_func`, which you can use in the rest of your config after the `source` line.

```ini
source = ~/.config/hypr/karazuri-umi.conf
```

### Waybar

The file defines a GTK color for each palette role, such as `@bg`, `@fg` and `@func`, plus `@accent`. It doesn't change your layout.

```sh
mkdir -p ~/.config/waybar
cp waybar/karazuri-umi.css ~/.config/waybar/
```

Import it at the top of `~/.config/waybar/style.css` and use the colors in your rules.

```css
@import "karazuri-umi.css";

window#waybar {
  background: @bg0;
  color: @fg;
}
```

### rofi

```sh
mkdir -p ~/.local/share/rofi/themes
cp rofi/karazuri-{umi,yoru,kami}.rasi ~/.local/share/rofi/themes/
```

Run `rofi-theme-selector` and choose a karazuri theme, or add `@theme "karazuri-umi"` to the end of `~/.config/rofi/config.rasi`.

### wofi

```sh
mkdir -p ~/.config/wofi
cp wofi/karazuri-umi.css ~/.config/wofi/style.css
```

Or keep your own `style.css` and run wofi with `--style ~/.config/wofi/karazuri-umi.css`.

### Raycast

On a Mac with Raycast installed, run the script. It opens one link per variant, and Raycast asks before it adds each theme.

```sh
sh raycast/install.sh
```

Choose a theme in **Raycast Settings → Appearance**. Raycast can follow the system appearance with a separate light and dark theme. The JSON files in `raycast/` are the same themes in the [ray.so](https://ray.so/themes) format.

### Spicetify

[Spicetify](https://spicetify.app) themes the Spotify desktop app. The `karazuri` theme has a color scheme for each variant.

```sh
cp -R spicetify/karazuri "$(dirname "$(spicetify -c)")/Themes/"
spicetify config current_theme karazuri color_scheme Umi
spicetify apply
```

Use `Yoru` or `Kami` as the color scheme for the other variants.

### Discord

The theme works with Discord client mods that load CSS themes, such as [Vencord](https://vencord.dev), [Vesktop](https://github.com/Vencord/Vesktop) and [BetterDiscord](https://betterdiscord.app). It follows Discord's light and dark setting. `karazuri.theme.css` uses Umi in dark mode and Kami in light mode, and `karazuri-yoru.theme.css` uses Yoru and Kami.

In Vencord or Vesktop, open **Settings → Vencord → Themes**, select **Open Themes Folder**, and copy the file there. Then turn it on in the same tab. In BetterDiscord, use the themes folder under **Settings → BetterDiscord → Themes**.

Client mods are against Discord's Terms of Service, so use them at your own risk. Discord changes its CSS variables from time to time, so some parts of the app may keep Discord's colors.

## Regenerating themes

The theme files are generated from `palette.json` in [karazuri/palette](https://github.com/karazuri/palette). Make color changes there and regenerate the files. With both repositories cloned side by side, run this from the extras repository.

```sh
python3 ../palette/scripts/build.py extras --out .
```

## License

MIT
