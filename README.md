# Marp Vertical Theme: Hackerman

A vertical (9:16) theme for [Marp](https://marp.app/) with a "hackerman" aesthetic.

## Features

*   **Vertical Aspect Ratio:** Designed for mobile viewing with a 9:16 aspect ratio.
*   **Hackerman Aesthetic:** Dark background, green text, monospace font, and glowing links.

## Usage

1.  Install the [Marp CLI](https://github.com/marp-team/marp-cli).
2.  Create a new Markdown file with the following front matter:

    ```yaml
    ---
    marp: true
    theme: hackerman
    ---
    ```

3.  Run the following command to generate your presentation:

    ```bash
    marp --theme hackerman.css --allow-unofficial-themes your-presentation.md
    ```

## Development

To preview the theme, you can use the included test presentation.

1.  Make sure you have [Node.js](https://nodejs.org/) installed.
2.  Run the `preview.sh` script:

    ```bash
    ./preview.sh
    ```

This will open a live preview of the `test/test.md` presentation with the `hackerman` theme.
