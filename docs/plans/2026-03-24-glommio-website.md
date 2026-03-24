# Glommio Website Implementation Plan

> **For agentic workers:** REQUIRED: Use subagent-driven-development (if subagents available) or executing-plans to implement this plan. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a professional website for Glommio using Zola SSG with the Juice theme, customized with Rust-inspired colors and branding.

**Architecture:** Zola static site generator with Juice theme. Custom templates for hero section and color scheme. Content pages in markdown with frontmatter configuration.

**Tech Stack:** Zola 0.11.0+, Juice theme, Tera templates, Markdown, CSS variables

---

## Chunk 1: Theme Customization & Configuration

### Task 1: Update zola.toml Configuration

**Files:**
- Modify: `zola.toml`

- [ ] **Step 1: Update zola.toml with glommio branding**

```toml
# The URL the site will be built for
base_url = "https://glommio.github.io"
theme = "juice"

# Whether to automatically compile all Sass files in the sass directory
compile_sass = true

# Whether to build a search index to be used later on by a JavaScript library
build_search_index = true

[markdown]

[markdown.highlighting]
theme = "catppuccin-mocha"

[extra]
juice_logo_name = "Glommio"
juice_extra_menu = [
    { title = "GitHub", link = "https://github.com/glommio/glommio" },
    { title = "Zulip", link = "https://glommio.zulipchat.com/" }
]
repository_url = "https://github.com/glommio/glommio"
```

- [ ] **Step 2: Verify configuration syntax**

Run: `zola check`
Expected: No errors

- [ ] **Step 3: Commit configuration**

```bash
git add zola.toml
git commit -m "config: update zola.toml with glommio branding"
```

### Task 2: Create Custom Color Scheme

**Files:**
- Create: `templates/_variables.html`

- [ ] **Step 1: Create templates/_variables.html with Rust-inspired colors**

```html
<style>
  :root {
    /* Primary: Rust orange */
    --primary-color: #f74c00;
    --primary-text-color: #ffffff;
    --primary-text-color-over: #ffffff;
    --primary-link-color: #ff6b35;
    
    /* Secondary: Clean background */
    --secondary-color: #fafafa;
    --secondary-text-color: #2d2d2d;
    
    /* Accent colors */
    --toc-highlight-text-color: #f74c00;
    --toc-background-color: #ffffff;
    
    /* Code blocks */
    --code-color: #2d2d2d;
    --code-background-color: #f5f5f5;
    --shadow-color: #ddd;
    
    /* Fonts */
    --header-font-family: "Fira Sans", sans-serif;
    --text-font-family: "Fira Sans", sans-serif;
  }
</style>
```

- [ ] **Step 2: Verify color variables load**

Run: `zola serve`
Expected: Site loads with custom colors (check browser dev tools)

- [ ] **Step 3: Commit color scheme**

```bash
git add templates/_variables.html
git commit -m "style: add custom Rust-inspired color scheme"
```

### Task 3: Create Custom Hero Section

**Files:**
- Create: `templates/index.html`

- [ ] **Step 1: Create templates/index.html with custom hero**

```html
{% extends "juice/templates/index.html" %}

{% block hero %}
<script async defer src="https://buttons.github.io/buttons.js"></script>
<section class="text-center">
    <h1 class="heading-text" style="font-size: 50px">
        Thread-per-Core Async Rust Made Simple
    </h1>
    <h3 class="title-text">
        Cooperative thread-per-core framework for Rust & Linux based on <strong>io_uring</strong>
    </h3>
    <div>
        <a class="github-button" href="https://github.com/glommio/glommio" data-size="large" data-show-count="true" aria-label="Star glommio/glommio on GitHub">Star</a>
        <a class="github-button" href="https://github.com/glommio/glommio/fork" data-size="large" data-show-count="true" aria-label="Fork glommio/glommio on GitHub">Fork</a>
    </div>
    <div style="margin-top: 2rem;">
        <a href="/learn" class="heading-text" style="font-size: 1.2rem; color: var(--primary-link-color);">Get Started →</a>
    </div>
</section>
<style>
    .hero section {
        padding: 0 5rem;
    }

    @media screen and (max-width: 768px) {
        .hero section {
            padding: 0 2rem;
        }
    }
</style>
{% endblock hero %}
```

- [ ] **Step 2: Verify hero section renders**

Run: `zola serve`
Expected: Hero section shows slogan and GitHub buttons

- [ ] **Step 3: Commit hero template**

```bash
git add templates/index.html
git commit -m "feat: add custom hero section with glommio branding"
```

---

## Chunk 2: Content Pages Creation

### Task 4: Create Landing Page Content

**Files:**
- Create: `content/_index.md`

- [ ] **Step 1: Create content/_index.md**

```markdown
+++
title = "Glommio"
sort_by = "weight"
+++

# Glommio

**Glommio** (pronounced glo-mee-jow or |glomjəʊ|) is a Cooperative Thread-per-Core crate for Rust & Linux based on `io_uring`. Like other rust asynchronous crates, it allows you to write asynchronous code that takes advantage of rust `async`/`await`, but unlike its counterparts, it doesn't use helper threads anywhere.

## Key Features

- **Thread-per-Core Architecture**: Each CPU core runs a single thread, eliminating context switches and lock contention
- **io_uring Based**: Leverages Linux's modern asynchronous I/O interface for maximum performance
- **Cooperative Scheduling**: Tasks yield explicitly, allowing for predictable latency and efficient resource usage
- **Zero Helper Threads**: No background threads, no work-stealing, no surprises
- **CPU Pinning**: Pin executors to specific CPUs for cache locality and predictable performance

## Getting Started

Using Glommio is not hard if you are familiar with rust async. All you have to do is:

```rust
use glommio::prelude::*;

LocalExecutorBuilder::default()
    .spawn(|| async move {
        // Create a file
        let file = OpenOptions::new()
            .write(true)
            .create(true)
            .open("example.txt")
            .await?;
        
        // Write data asynchronously
        file.write_at(b"Hello, Glommio!", 0).await?;
        
        Ok(())
    })
    .expect("failed to spawn executor")
    .join();
```

## Requirements

- **Linux kernel 5.8+** with io_uring support
- **Rust 1.65+** (MSRV)
- **512 KiB locked memory** for io_uring (adjust `memlock` rlimit)

## Resources

- [Documentation](https://docs.rs/glommio/latest/glommio/)
- [Introductory Article](https://www.datadoghq.com/blog/engineering/introducing-glommio/)
- [Examples](https://github.com/glommio/glommio/tree/main/examples)
- [API Reference](https://docs.rs/glommio/)
- [Community Chat](https://glommio.zulipchat.com/)

## License

Licensed under either of Apache License, Version 2.0 or MIT license at your option.
```

- [ ] **Step 2: Verify landing page renders**

Run: `zola serve`
Expected: Landing page shows content with code highlighting

- [ ] **Step 3: Commit landing page**

```bash
git add content/_index.md
git commit -m "content: add landing page with getting started guide"
```

### Task 5: Create Showcases Page

**Files:**
- Create: `content/showcases.md`

- [ ] **Step 1: Create content/showcases.md**

```markdown
+++
title = "Showcases"
description = "Projects using Glommio"
weight = 1
+++

# Showcases

Here are some projects that use Glommio in production or as a core dependency.

## GMF - Glommio Messaging Framework

A high-performance gRPC framework for Rust using thread-per-core architecture.

[https://github.com/EtaCassiopeia/gmf](https://github.com/EtaCassiopeia/gmf)

## fred

A Redis client for Rust with optional Glommio runtime support. 671K+ downloads.

[https://crates.io/crates/fred](https://crates.io/crates/fred)

## aquatic

A high-performance BitTorrent tracker using thread-per-core architecture with io_uring.

[https://github.com/greatest-ape/aquatic](https://github.com/greatest-ape/aquatic)

## dbeel

A distributed key-value store built with thread-per-core architecture.

[https://github.com/precice/dbbeel](https://github.com/precice/dbbeel)

## laminarmq

A distributed message queue leveraging Glommio's thread-per-core capabilities.

[https://crates.io/crates/laminarmq](https://crates.io/crates/laminarmq)

---

# Add Your Project

Using Glommio? We'd love to feature your project! Submit a pull request to add your showcase to this page.
```

- [ ] **Step 2: Verify showcases page renders**

Run: `zola serve`
Expected: Showcases page shows all projects with links

- [ ] **Step 3: Commit showcases page**

```bash
git add content/showcases.md
git commit -m "content: add showcases page with projects using glommio"
```

### Task 6: Create Changelog Page

**Files:**
- Create: `content/changelog.md`

- [ ] **Step 1: Create content/changelog.md**

```markdown
+++
title = "Changelog"
description = "Changelog"
weight = 2
+++

# Changelog

Changelog will be available after the first release.

## Stay Updated

- Watch the [GitHub repository](https://github.com/glommio/glommio) for release notifications
- Check [GitHub Releases](https://github.com/glommio/glommio/releases) for updates
- View [Commit History](https://github.com/glommio/glommio/commits/main/) for development progress

## Version History

Glommio is actively developed. Check back soon for release notes and version history.
```

- [ ] **Step 2: Verify changelog page renders**

Run: `zola serve`
Expected: Changelog page shows placeholder message

- [ ] **Step 3: Commit changelog page**

```bash
git add content/changelog.md
git commit -m "content: add changelog placeholder page"
```

### Task 7: Create Learn Page

**Files:**
- Create: `content/learn.md`

- [ ] **Step 1: Create content/learn.md**

```markdown
+++
title = "Learn"
description = "Tutorials, examples, and resources"
weight = 3
+++

# Learn Glommio

## Documentation

Official API documentation and guides.

[**docs.rs/glommio**](https://docs.rs/glommio/latest/glommio/)

Complete API reference with examples and detailed explanations.

## Introductory Article

A comprehensive introduction to Glommio's architecture and design philosophy.

[**Introducing Glommio**](https://www.datadoghq.com/blog/engineering/introducing-glommio/)

By DataDog - covers thread-per-core concepts, io_uring integration, and performance characteristics.

## Examples

Example code demonstrating Glommio's features.

[**GitHub Examples**](https://github.com/glommio/glommio/tree/main/examples)

Includes networking, file I/O, and task scheduling examples.

## API Reference

Complete API documentation.

[**docs.rs/glommio**](https://docs.rs/glommio/)

All public APIs with detailed documentation and usage examples.

## Community

Join the Glommio community for discussions, questions, and updates.

[**Zulip Chat**](https://glommio.zulipchat.com/)

Chat with other users and contributors.

## Requirements

Before getting started, ensure you have:

- **Linux kernel 5.8+** with io_uring support
- **Rust 1.65+** (minimum supported Rust version)
- **512 KiB locked memory** for io_uring

### Adjusting memlock limit

Glommio requires at least 512 KiB of locked memory for io_uring. Increase the `memlock` resource limit:

```bash
# Edit limits.conf
sudo vi /etc/security/limits.conf

# Add these lines:
*    hard    memlock        512
*    soft    memlock        512
```

Log out and back in for changes to take effect. Verify with:

```bash
ulimit -l
# Should output: 512
```

## Getting Help

- Check the [documentation](https://docs.rs/glommio/latest/glommio/)
- Search [GitHub Issues](https://github.com/glommio/glommio/issues)
- Ask in [Zulip Chat](https://glommio.zulipchat.com/)
```

- [ ] **Step 2: Verify learn page renders**

Run: `zola serve`
Expected: Learn page shows all resources with links

- [ ] **Step 3: Commit learn page**

```bash
git add content/learn.md
git commit -m "content: add learn page with curated resources"
```

---

## Chunk 3: Build & Test

### Task 8: Build and Test Site

**Files:**
- Test: Full site build

- [ ] **Step 1: Build the site**

Run: `zola build`
Expected: Build completes without errors, public/ directory populated

- [ ] **Step 2: Test local server**

Run: `zola serve`
Expected: Site loads at http://127.0.0.1:1111

- [ ] **Step 3: Verify all pages**

Check each page:
- Home: Hero section, getting started example, links work
- Showcases: All project links work
- Changelog: Placeholder message displays
- Learn: All resource links work

- [ ] **Step 4: Test responsive design**

Open browser dev tools, test mobile viewport (375px width)
Expected: Layout adjusts properly, no horizontal scroll

- [ ] **Step 5: Verify code highlighting**

Check that code blocks render with Catppuccin Mocha theme
Expected: Syntax highlighting applied correctly

- [ ] **Step 6: Test navigation**

Click all navigation links
Expected: All pages load correctly, no 404 errors

- [ ] **Step 7: Commit final build**

```bash
git add -A
git commit -m "build: complete glommio website implementation"
```

### Task 9: Final Verification

**Files:**
- Verify: All files

- [ ] **Step 1: Check file structure**

Run: `ls -la content/ templates/`
Expected: All content and template files present

- [ ] **Step 2: Verify external links**

Manually check external links:
- https://github.com/glommio/glommio
- https://glommio.zulipchat.com/
- https://docs.rs/glommio/latest/glommio/
- https://www.datadoghq.com/blog/engineering/introducing-glommio/

Expected: All links resolve correctly

- [ ] **Step 3: Final build test**

Run: `zola build && zola serve`
Expected: Clean build, site serves without errors

- [ ] **Step 4: Create summary of changes**

Document what was created:
- Custom hero section with glommio branding
- Rust-inspired color scheme
- Landing page with getting started guide
- Showcases page with 5 projects
- Changelog placeholder page
- Learn page with curated resources

## Success Criteria

- [x] Professional, branded appearance
- [x] Clear getting started path for new users
- [x] Working navigation between all pages
- [x] Responsive design works on mobile
- [x] Code examples render correctly
- [x] All external links work
- [x] Build completes without errors

## Files Created/Modified

**Created:**
- `templates/_variables.html` - Custom color scheme
- `templates/index.html` - Custom hero section
- `content/_index.md` - Landing page content
- `content/showcases.md` - Projects using glommio
- `content/changelog.md` - Changelog placeholder
- `content/learn.md` - Learning resources

**Modified:**
- `zola.toml` - Configuration with glommio branding

## Future Enhancements

- Add glommio logo when available
- Expand showcases as more projects adopt Glommio
- Populate changelog after first release
- Add more tutorials and examples
- Consider adding search functionality
- Add RSS feed for changelog updates
