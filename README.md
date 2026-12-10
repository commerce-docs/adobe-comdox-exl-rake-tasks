# Adobe Commerce Docs in ExL Rake Tasks

A collection of reusable Rake tasks for maintaining Adobe Experience League documentation repositories. This gem provides standardized tools for managing include relationships, timestamps, images, and other common documentation maintenance tasks.

## Features

- **Include Management**: Automatically discover and maintain include file relationships
- **Timestamp Updates**: Keep main files updated with latest include file changes
- **What's New Generation**: Generate news digests from GitHub activity
- **Image Optimization**: Find and optimize unused images
- **Include Auditing**: Identify orphaned include files
- **Utility Tasks**: Template rendering and task management

## Installation

Add these lines to your repository's `Gemfile`:

```ruby
gem 'adobe-comdox-exl-rake-tasks', git: 'https://github.com/commerce-docs/adobe-comdox-exl-rake-tasks.git'

# Git source for the required whatsup_github runtime dependency
gem 'whatsup_github', git: 'https://github.com/commerce-docs/whatsup_github', tag: 'v2.1.1'
```

Then execute:

```bash
bundle install
```

> **Note:** The gemspec requires `whatsup_github` 2.1 or later within version 2. Keep the Git source above even if you don't use the `whatsnew` task: compatible versions are not currently published on RubyGems.

## Usage

Once installed, all tasks are automatically available in your repository. You can list all available tasks with:

```bash
bundle exec rake -T
```

### Include Management

Maintain include file relationships and timestamps:

```bash
# Discover and maintain include relationships
bundle exec rake includes:maintain_relationships

# Update timestamps in main files
bundle exec rake includes:maintain_timestamps

# Run both tasks in sequence
bundle exec rake includes:maintain_all

# Find unused include files
bundle exec rake includes:unused
```

### What's New Generation

Generate news digests from GitHub activity:

```bash
# Generate What's New digest since last update
bundle exec rake whatsnew

# Generate for specific time period
bundle exec rake whatsnew since="jul 4"
```

### Image Management

Optimize and audit images:

```bash
# Optimize images in modified files
bundle exec rake images:optimize

# Find unused images
bundle exec rake images:unused

# Convert SVG images to PNG - path may be a directory or a single file
bundle exec rake images:svg_to_png path=help/assets
bundle exec rake images:svg_to_png path=help/assets/diagram.svg

# Check SVG images against the 140 KB size limit for ExL
bundle exec rake images:check_size path=help/assets
```

`images:svg_to_png` picks a converter automatically and keeps the original SVG:

- SVGs that embed rich text via `<foreignObject>` (e.g. draw.io/diagrams.net
  exports) are rendered with **Google Chrome or Chromium** when available,
  since neither librsvg nor ImageMagick support `foreignObject` and would
  otherwise silently fall back to a truncated placeholder. If no
  Chromium-based browser is found, the task warns and falls through to the
  options below anyway.
- **librsvg** (`rsvg-convert`) is preferred for everything else when
  installed - it resolves named fonts more reliably than ImageMagick's
  built-in SVG renderer.
- **ImageMagick** (`magick`/`convert`) is used as a fallback if librsvg isn't
  installed.
- **Google Chrome or Chromium** is used as a last resort for any SVG (not
  just `foreignObject` ones) if neither librsvg nor ImageMagick is
  installed - useful in CI environments (e.g. GitHub Actions' `ubuntu-latest`
  runners) that ship a browser but not the other tools.

Install at least one converter:

```bash
# macOS
brew install librsvg imagemagick

# Debian/Ubuntu
apt-get install librsvg2-bin imagemagick
```

### Utility Tasks

```bash
# Render templated files from the Jekyll helper directory
bundle exec rake render

# Show task help
bundle exec rake -T
```

## Configuration

The gem automatically detects your repository structure and works with the standard Adobe docs layout:

```
repository/
├── help/
│   ├── _includes/          # Include files
│   └── *.md               # Main documentation files
├── include-relationships.yml  # Generated relationships file
└── Rakefile               # Your main Rakefile
```

### Render configuration

Run `bundle exec rake render` from the Jekyll helper directory, such as
`_jekyll/` or `_helper/`. The task always uses the current directory as the
helper directory; any `helper_dir` setting is ignored.

The task detects the output destination from the Git repository root:

- If `src/pages` exists, use `src/pages/_includes/templated`.
- Otherwise, if `help/_includes` exists, use `help/_includes/templated`.

If both directories exist, `src/pages` takes precedence. The task fails before
building if neither directory exists or the Git repository root cannot be
determined. The root is the nearest ancestor (including the current directory)
containing a `.git` file or directory; rendering does not require the Git
executable. Any `templated_dest` setting in `_config.yml` is ignored.
Jekyll builds into `./_site`, and rendered files from `./_site/templated` are
copied to the detected destination. Both build paths remain relative to the
current Jekyll helper directory.

The gem includes Jekyll and its `bigdecimal` runtime requirement for Ruby 3.4
and later. If Jekyll cannot start, the task preserves its error output to help
identify missing dependencies or other startup failures.

### Upgrading from 0.5.0

- Run `render` from the directory containing the Jekyll site, such as `_jekyll/`
  or `_helper/`, rather than relying on the previous `../_jekyll` resolution.
- Ensure the helper directory is inside the intended Git repository, with either
  `src/pages` or `help/_includes` at its root. Rendering does not require the Git
  executable as of 0.6.1.
- Check the detected destination. If both layouts exist, rendered templates now
  go to `src/pages/_includes/templated`, not `help/_includes/templated`.
- Invoke include maintenance explicitly if your workflow needs it; `render` no
  longer runs `includes:maintain_all` automatically:

  ```bash
  bundle exec rake render includes:maintain_all
  ```

## Development

### Building the Gem

```bash
gem build adobe-comdox-exl-rake-tasks.gemspec
```

### Installing Locally

```bash
gem install ./adobe-comdox-exl-rake-tasks-0.6.2.gem
```

### Running Tests

```bash
bundle exec rake test
```

Run the suite in a normal shell or CI runner (e.g. GitHub Actions), not inside a
restrictive command sandbox. The integration tests shell out to real tools: they
create a throwaway git repository under `tmp/test_workspace` and run `git init` /
`git commit` against it, and one `images:svg_to_png` test launches headless
Chrome/Chromium. A sandbox that blocks subprocess execution, git writes, or the
browser's user-data directory will cause spurious failures (for the git-backed
tests, `git` then resolves to the outer repository and finds no history). All
tests pass in an unsandboxed environment where `git` and a Chromium-based browser
are available.

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

For issues and questions, please open an issue on the GitHub repository or contact the Adobe Documentation Team.
