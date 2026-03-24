# Glommio Website Design Specification

**Date:** 2026-03-24  
**Project:** glommio-site  
**Theme:** Zola SSG with Juice theme

## Overview

Build a professional website for the Glommio project - a thread-per-core crate for Rust & Linux based on io_uring. The site will use Zola static site generator with the Juice theme, customized with Rust-inspired colors and branding.

## Goals

- Create a professional, branded web presence for Glommio
- Provide clear getting started guidance for new users
- Showcase projects using Glommio
- Curate learning resources and documentation
- Establish a changelog for future releases

## Site Structure

### File Architecture

```
glommio-site/
├── content/
│   ├── _index.md          # Landing page content
│   ├── showcases.md        # Projects using glommio
│   ├── changelog.md        # Changelog (placeholder)
│   └── learn.md            # Tutorials & resources
├── templates/
│   ├── index.html          # Custom hero section
│   └── _variables.html     # Custom color scheme
├── static/
│   └── glommio-logo.svg    # Logo (if available)
├── sass/
│   └── _extra.scss         # Additional styles
└── zola.toml               # Configuration
```

### Navigation

- **Home** (landing page)
- **Showcases** (weight = 1)
- **Changelog** (weight = 2)
- **Learn** (weight = 3)

## Page Designs

### 1. Landing Page (_index.md)

**Hero Section:**
- Slogan: "Thread-per-Core Async Rust Made Simple"
- Subtitle: "Cooperative thread-per-core framework for Rust & Linux based on io_uring"
- Call-to-action buttons:
  - "Get Started" → links to learn page
  - "GitHub" → with star button integration
  - "Zulip Chat" → https://glommio.zulipchat.com/
- Optional glommio logo

**Getting Started Example:**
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

**Content Sections:**
- Brief overview of Glommio
- Key features:
  - Thread-per-core architecture
  - io_uring-based I/O
  - Cooperative scheduling
  - No helper threads
- Links to documentation and resources

### 2. Showcases Page (showcases.md)

**Content:**
- Introduction: "Projects using Glommio"
- List of 3-5 projects researched from:
  - GitHub repositories with glommio in dependencies
  - crates.io reverse dependencies
  - Community contributions
- Format for each project:
  - Project name (heading)
  - Brief description
  - Link to project
- Call for contributions: "Using Glommio? Submit a PR to add your project!"

### 3. Changelog Page (changelog.md)

**Content:**
- Placeholder message: "Changelog will be available after the first release"
- Link to GitHub commits: https://github.com/glommio/glommio/commits/main/
- Link to GitHub releases: https://github.com/glommio/glommio/releases
- Note: "Subscribe to releases to get notified of updates"

### 4. Learn Page (learn.md)

**Content:**
- **Documentation**
  - Link: https://docs.rs/glommio/latest/glommio/
  - Description: "Official API documentation on docs.rs"

- **Introductory Article**
  - Link: https://www.datadoghq.com/blog/engineering/introducing-glommio/
  - Description: "Comprehensive introduction to Glommio by DataDog"

- **Examples**
  - Link: https://github.com/glommio/glommio/tree/main/examples
  - Description: "Example code in the Glommio repository"

- **API Reference**
  - Link: https://docs.rs/glommio/
  - Description: "Complete API reference"

- **Community**
  - Link: https://glommio.zulipchat.com/
  - Description: "Join the Glommio community on Zulip"

## Visual Design

### Color Scheme (Rust-inspired)

```css
:root {
  /* Primary: Rust orange */
  --primary-color: #f74c00;
  --primary-text-color: #ffffff;
  --primary-text-color-over: #ffffff;
  --primary-link-color: #ff6b35;
  
  /* Secondary: Clean background */
  --secondary-color: #fafafa;
  --secondary-text-color: #2d2d2d;
  
  /* Accent: Deep blue for contrast */
  --toc-highlight-text-color: #f74c00;
  --toc-background-color: #ffffff;
  
  /* Code blocks */
  --code-color: #2d2d2d;
  --code-background-color: #f5f5f5;
  
  /* Fonts */
  --header-font-family: "Fira Sans", sans-serif;
  --text-font-family: "Fira Sans", sans-serif;
}
```

### Typography

- Headers: Fira Sans (from juice theme)
- Body text: Fira Sans
- Code: Catppuccin Mocha theme (configured in zola.toml)
- Clean, modern look with good contrast

### Hero Styling

- Full-screen hero section
- Gradient background (orange to red tones)
- White text for maximum readability
- GitHub star/fork buttons integrated
- Responsive design for mobile devices

## Configuration

### zola.toml Updates

```toml
[extra]
juice_logo_name = "Glommio"
juice_logo_path = "glommio-logo.svg"  # if available
juice_extra_menu = [
    { title = "GitHub", link = "https://github.com/glommio/glommio" },
    { title = "Zulip", link = "https://glommio.zulipchat.com/" }
]
repository_url = "https://github.com/glommio/glommio"
```

## Implementation Tasks

### 1. Theme Customization

- Create `templates/index.html` to override hero block
- Create `templates/_variables.html` with custom color scheme
- Update `zola.toml` with configuration

### 2. Research

- Find 3-5 projects using Glommio:
  - Search GitHub for "glommio" in Cargo.toml files
  - Check crates.io for reverse dependencies
  - Look for mentions in Rust community

### 3. Content Creation

- Write landing page content with getting started example
- Create showcases page with researched projects
- Create changelog placeholder page
- Create learn page with curated resources

### 4. Build & Test

- Run `zola serve` locally
- Test all navigation links
- Verify responsive design
- Check code syntax highlighting
- Test on multiple browsers

## Technical Constraints

- Use existing juice theme features (no major template rewrites)
- No custom JavaScript required
- Pure CSS customization
- Maintain compatibility with Zola 0.11.0+
- Keep build process simple (just `zola build`)

## Success Criteria

- Professional, branded appearance
- Clear getting started path for new users
- Working navigation between all pages
- Responsive design works on mobile
- Code examples render correctly
- All external links work
- Build completes without errors

## Future Enhancements

- Add glommio logo when available
- Expand showcases as more projects adopt Glommio
- Populate changelog after first release
- Add more tutorials and examples
- Consider adding search functionality
- Add RSS feed for changelog updates
