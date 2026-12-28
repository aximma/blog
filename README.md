# [Inside & Outside](https://aximma.github.io/blog/)

Notes on the world outside, the thoughts inside, and everything in between.

## Theme and setup

Built with [Hugo](https://gohugo.io/) and [Icy](https://github.com/DejavuMoe/hugo-theme-icy), a theme by Dejavu Moe.

### Run locally

Install [Git](https://git-scm.com/) and [Hugo](https://gohugo.io/installation/) 0.158.0 or later.

Clone the repository with its theme and start the development server.

```bash
git clone --recurse-submodules https://github.com/aximma/blog.git
cd blog
hugo server
```

Open [localhost:1313](http://localhost:1313/) in your browser.

### Install Icy

To use Icy in your own Hugo project, add it as a Git submodule.

```bash
git submodule add https://github.com/DejavuMoe/hugo-theme-icy.git themes/hugo-theme-icy
```

Add the following settings to your `hugo.toml` file.

```toml
theme = 'hugo-theme-icy'

[markup.goldmark.parser]
  wrapStandAloneImageWithinParagraph = false
  [markup.goldmark.parser.attribute]
    block = true
```

See the [official installation guide](https://icy.zsh.moe/docs/installation/) for more details.
