source 'https://rubygems.org'

group :jekyll_plugins do
  gem 'jekyll'
  gem 'jekyll-feed'
  gem 'jekyll-sitemap'
  gem 'jekyll-redirect-from'
  gem 'jemoji'
  gem 'webrick', '~> 1.8'
end

# Keep this unpinned: the Pages workflow (Ruby 3.3) needs the newest github-pages
# (jekyll 3.10.x). Pinning ~> 221 downgrades jekyll to 3.9.0, which breaks the build.
# For local preview on macOS system Ruby 2.6 use Gemfile.local instead:
#   BUNDLE_GEMFILE=Gemfile.local bundle install && BUNDLE_GEMFILE=Gemfile.local bundle exec jekyll serve
gem 'github-pages'
