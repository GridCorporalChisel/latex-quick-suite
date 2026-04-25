# Visual Studio Code LaTeX Workshop Extension



[![TeX Live on Windows](https://github.com/GridCorporalChisel/latex-quick-suite/workflows/TeX%20Live%20on%20Windows/badge.svg)](https://github.com/GridCorporalChisel/latex-quick-suite/actions?query=workflow%3A%22TeX+Live+on+Windows%22)
[![TeX Live on macOS](https://github.com/GridCorporalChisel/latex-quick-suite/workflows/TeX%20Live%20on%20macOS/badge.svg)](https://github.com/GridCorporalChisel/latex-quick-suite/actions?query=workflow%3A%22TeX+Live+on+macOS%22)
[![TeX Live on Linux](https://github.com/GridCorporalChisel/latex-quick-suite/workflows/TeX%20Live%20on%20Linux/badge.svg)](https://github.com/GridCorporalChisel/latex-quick-suite/actions?query=workflow%3A%22TeX+Live+on+Linux%22)

LaTeX Workshop is an extension for [Visual Studio Code](https://code.visualstudio.com/), aiming to provide core features for LaTeX typesetting with Visual Studio Code.

This project won't be successful without contributions from the community, especially from the current and past key contributors:

- Jerome Lelong [`@jlelong`](https://github.com/jlelong)
- Takashi Tamura [`@tamuratak`](https://github.com/tamuratak)
- Tecosaur [`@tecosaur`](https://github.com/tecosaur)
- James Booth [`@jabooth`](https://github.com/jabooth)

Thank you so much!

**Note that the latest version of LaTeX-Workshop requires at least VSCode `1.114.0` (April 2026 or later).**

## Manual

The manual of the extension is maintained as a [wiki](https://github.com/GridCorporalChisel/latex-quick-suite/wiki)

### Table of Contents

- [Home](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Home)
- [Installation and basic settings](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Install)
  - [Requirements](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Install#requirements)
  - [Installation](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Install#installation)
  - [Setting PATH environment variable](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Install#setting-path-environment-variable)
  - [Settings](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Install#settings)
  - [Usage](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Install#usage)
    - [Supported languages](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Install#supported-languages)
  - [Using Docker](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Install#using-docker)
  - [Using WSL](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Install#using-wsl)
- [Compiling](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Compile)
  - [Building the document](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Compile#building-the-document)
  - [Terminating the current compilation](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Compile#terminating-the-current-compilation)
  - [Auto build LaTeX](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Compile#auto-build-latex)
  - [LaTeX recipes](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Compile#latex-recipes)
    - [LaTeX tools](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Compile#latex-tools)
    - [Placeholders](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Compile#placeholders)
  - [Multi file projects](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Compile#multi-file-projects)
  - [Cleaning generated files](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Compile#cleaning-generated-files)
  - [Catching errors and warnings](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Compile#catching-errors-and-warnings)
  - [External build command](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Compile#external-build-command)
  - [Magic comments](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Compile#magic-comments)
  - [Building a `.jnw` file](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Compile#building-a-jnw-file)
  - [Building a `.rnw` file](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Compile#building-a-rnw-file)
- [Linting](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Linters)
  - [Duplicate labels](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Linters#duplicate-labels)
  - [Chktex](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Linters#chktex)
- [Viewing & SyncTeX](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/View)
  - [Internal PDF viewer](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/View#internal-pdf-viewer)
    - [Color](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/View#color)
    - [Invert mode](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/View#invert-mode)
  - [SyncTeX](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/View#synctex)
  - [External PDF viewer](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/View#external-pdf-viewer)
    - [Using SyncTeX with an external viewer](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/View#using-synctex-with-an-external-viewer)
- [Formatting](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Format)
  - [LaTeX files](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Format#LaTeX-files)
  - [Bibtex files](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Format#Bibtex-files)
- [Intellisense](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Intellisense)
  - [Citations](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Intellisense#Citations)
  - [References](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Intellisense#References)
  - [Commands](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Intellisense#Commands)
  - [Environments](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Intellisense#Environments)
  - [Files](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Intellisense#files)
  - [Bibtex Files](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Intellisense#bibtex-files)
  - [`@` suggestions](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Intellisense#-suggestions)
    - [Inserting Greek letters](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Intellisense#inserting-greek-letters)
    - [Handy mathematical helpers](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Intellisense#Handy-mathematical-helpers)
- [Snippets and shortcuts](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Snippets)
  - [Environments](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Snippets#Environments)
  - [Sectioning](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Snippets#Sectioning)
  - [Font commands](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Snippets#font-commands-and-snippets)
  - [Mathematical font commands](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Snippets#Mathematical-font-commands)
  - [Surrounding text](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Snippets#surrounding-text)
  - [Miscellaneous actions](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Snippets#Miscellaneous-Actions)
- [Hovering and previewing features](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Hover)
  - [Documentation of a package](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Hover#documentation-of-a-package)
  - [Previewing equations](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Hover#previewing-equations)
  - [Previewing graphics](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Hover#previewing-graphics)
  - [Previewing citation details](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Hover#previewing-citation-details)
  - [Previewing references](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Hover#previewing-references)
  - [Documentation of a command](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Hover#documentation-of-a-command)
- [Playing with environments](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Environments)
  - [Inserting an environment](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Environments#inserting-an-environment)
  - [Itemize like environments](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Environments#Itemize-like-environments)
  - [Navigating and selecting](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Environments#Navigating-and-selecting)
  - [Changing between `\[...\]` and `\begin{}...\end{}`](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Environments#changing-between--and-beginend)
  - [Closing the current environment](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Environments#Closing-the-current-environment)
  - [Surrounding selection with an environment](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Environments#Surrounding-selection-with-an-environment)
- [Extra features](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/ExtraFeatures)
  - [Structure of the document](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/ExtraFeatures#structure-of-the-document)
  - [Code folding](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/ExtraFeatures#code-folding)
  - [Counting words](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/ExtraFeatures#counting-words)
  - [Literate programming support using LaTeX](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/ExtraFeatures#Literate-programming-support-using-LaTeX)
- [VS Code Remote Development](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Remote)
- [FAQ and common issues](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/FAQ)

## Features (Taster)

This is not a complete list but rather a preview of some of the coolest features.

- Build LaTeX (including BibTeX) to PDF automatically on save.

  <img src="https://raw.githubusercontent.com/GridCorporalChisel/latex-quick-suite/main/images/build.gif" alt="build process gif" height="20px">

- View PDF on-the-fly (in VS Code or browser).

  <img src="https://raw.githubusercontent.com/GridCorporalChisel/latex-quick-suite/main/images/preview.gif" alt="demo of preview feature" height="220px">

- Direct and reverse [SyncTeX](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/View#synctex). Click to jump between location in `.tex` source and PDF and vice versa.

  <img src="https://raw.githubusercontent.com/GridCorporalChisel/latex-quick-suite/main/images/synctex.gif" alt="demo of SyncTeX" height="220px">

- Intellisense, including completions for bibliography keys (`\cite{}`) and labels (`\ref{}`).

  <img src="https://raw.githubusercontent.com/GridCorporalChisel/latex-quick-suite/main/images/ref.gif" alt="intellisense demo" height="80px">

- LaTeX log parser, with errors and warnings in LaTeX build automatically reported in VS Code.

  <img src="https://raw.githubusercontent.com/GridCorporalChisel/latex-quick-suite/main/images/errors.png" alt="error reporting demo" height="125px">

  - Linting

  <img src="https://raw.githubusercontent.com/GridCorporalChisel/latex-quick-suite/main/images/chktex.gif" alt="auto \item demo" height="90px">

- [Snippets](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Snippets)
  - A lot of LaTeX commands can be typed using snippets starting in `\`, then type part of the command to narrow the search.

    <img src="https://raw.githubusercontent.com/GridCorporalChisel/latex-quick-suite/main/images/subparagraph.gif" alt="auto \item demo" height="80px">

  - Surround some selected text with a LaTeX command using <kbd>ctrl</kbd>+<kbd>l</kbd>, <kbd>ctrl</kbd>+<kbd>w</kbd> (<kbd>⌘</kbd>+<kbd>l</kbd>, <kbd>⌘</kbd>+<kbd>w</kbd> on Mac). A new menu pops up to select the command. This works with multi selections. The former approach using `\` has been deprecated.

    <img src="https://raw.githubusercontent.com/GridCorporalChisel/latex-quick-suite/main/images/wrap.gif" alt="wrap demo" height="140px">

  - We also provide a few other suggestion mechanisms
    - Greek letters are obtained as `@` + `letter`. Some letters have variants, which are available as `@v` + `letter`. See [here](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Intellisense#inserting-greek-letters).

        <img src="https://raw.githubusercontent.com/GridCorporalChisel/latex-quick-suite/main/images/greek_letter.gif" alt="greek letters demo" height="20px">

    - Common environments can be obtained by `BXY` where `XY` are the first two letters of the environment name, eg. `BEQ` gives the `equation` environment. If you want the star version of the environment, use `BSXX`, eg. `BSEQ` gives the `equation*` environment. See [here](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Intellisense#Handy-mathematical-helpers).

        <img src="https://raw.githubusercontent.com/GridCorporalChisel/latex-quick-suite/main/images/BSAL_snippet.gif" alt="BSAL demo" height="55px">
    - Common font commands can be obtained by `FXY` where `XY` are the last two letters of the font command name, eg. `FIT` gives `\textit{}`. See [here](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Snippets#font-commands-and-snippets).

        <img src="https://raw.githubusercontent.com/GridCorporalChisel/latex-quick-suite/main/images/FBF_snippet.gif" alt="FBF demo" height="20px">
    - Many other maths symbols can be obtained with the `@` prefix. See [here](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Snippets#Handy-mathematical-helpers).

      <img src="https://raw.githubusercontent.com/GridCorporalChisel/latex-quick-suite/main/images/frac.gif" alt="\frac shortcut demo" height="20px">
      <img src="https://raw.githubusercontent.com/GridCorporalChisel/latex-quick-suite/main/images/int.gif" alt="\int shortcut demo" height="20px">
- [Shortcuts](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Snippets#font-commands-and-snippets)
  - In addition to snippets, there are shortcuts provided by the extension that allow you to easily format text (and one or two other things).

    <img src="https://raw.githubusercontent.com/GridCorporalChisel/latex-quick-suite/main/images/emph.gif" alt="\emph{} demo" height="20px">
- When the current line starts with `\item` or `\item[]`, hitting `Enter` automatically adds a newline starting in the same way. For a better handling of the last item, hitting `Enter` on a line only containing `\item` or `\item[]` actually deletes the content of the line. The `alt+Enter` is bind to the standard newline command. This automatic insertion of `\item` can be deactivated by setting `latex-workshop.bind.enter.key` to `false`.

    <img src="https://raw.githubusercontent.com/GridCorporalChisel/latex-quick-suite/main/images/auto_item.gif" alt="auto \item demo" height="80px">

- [Preview on hover](https://github.com/GridCorporalChisel/latex-quick-suite/wiki/Hover#previewing-equations). Hovering over the start tag of a math environment causes a mathjax preview to pop up.

    <img src="https://raw.githubusercontent.com/GridCorporalChisel/latex-quick-suite/main/images/hover.gif" alt="equation hover demo" height="120px">

## GitHub

The code for this extension is available on github at: https://github.com/GridCorporalChisel/latex-quick-suite

## Like this work?

- :smile: Star this project on GitHub and Visual Studio Marketplace
- :blush: Leave a comment
- :relaxed: Thank the develops and community for their effort.

## License

[MIT](https://opensource.org/licenses/MIT)
