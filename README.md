# CherryBlossom

A dark RStudio editor theme inspired by cherry blossoms in spring. Deep forest greens meet soft pinks and blossoms for a calm, beautiful coding environment.

![CherryBlossom theme preview](screenshot.png)

## Features

- Dark theme with a cherry blossom background image
- Soft pink and green syntax highlighting
- Rainbow parentheses in pink and green tones
- Styled terminal, command palette, and all RStudio panes

## Installation

### Option 1: RStudio GUI

1. Download [`CherryBlossom.rstheme`](CherryBlossom.rstheme) from this repo (click the file, then click the download button)
2. In RStudio, go to **Tools > Global Options > Appearance**
3. Click **Add...**
4. Select the downloaded `CherryBlossom.rstheme` file
5. Choose **CherryBlossom** from the theme list and click **Apply**

### Option 2: Manual install

Copy the theme file directly into your RStudio themes directory:

**macOS / Linux:**

```bash
curl -o ~/.config/rstudio/themes/CherryBlossom.rstheme \
  https://raw.githubusercontent.com/elisadamico/CherryBlossom-rstheme/main/CherryBlossom.rstheme
```

**Windows:**

Download [`CherryBlossom.rstheme`](CherryBlossom.rstheme) and place it in:

```
%LOCALAPPDATA%\RStudio\themes\
```

Then restart RStudio and select it under **Tools > Global Options > Appearance**.

### Option 3: Using `rstudioapi`

```r
rstudioapi::addTheme("https://raw.githubusercontent.com/elisadamico/CherryBlossom-rstheme/main/CherryBlossom.rstheme", apply = TRUE)
```

## Color Palette

| Element         | Color                                                        |
| --------------- | ------------------------------------------------------------ |
| Background      | `#0a100a` |
| Text            | `#f0e8ec` |
| Pink accent     | `#ff85a2` |
| Rose            | `#ffb7d5` |
| Deep pink       | `#b53868` |
| Forest green    | `#268a42` |
| Dark green      | `#1e7a3c` |
| Gutter          | `#152a1a` |

## License

MIT
