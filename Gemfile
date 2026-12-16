source "https://rubygems.org"

# Same Jekyll and plugin versions as the GitHub Pages build that publishes the site
# (https://pages.github.com/versions/). The "github-pages" gem itself can't be used
# here: it needs Ruby < 4.0. Bump these when GitHub's versions change.
gem "jekyll", "~> 3.10.0"
gem "kramdown", "~> 2.4.0"
gem "kramdown-parser-gfm", "~> 1.1.0"

gem "webrick", "~> 1.7"

gem "wdm", "~> 0.1.1" if Gem.win_platform?

# Plugins (must be supported by GitHub Pages)
group :jekyll_plugins do
  gem "jekyll-seo-tag", "~> 2.8.0"
  gem "jekyll-sitemap", "~> 1.4.0"
end

# Former default gems that Ruby 4.0 no longer ships
gem "logger", "~> 1.7"

gem "csv", "~> 3.3"

gem "base64", "~> 0.3.0"

gem "bigdecimal", "~> 4.1"
