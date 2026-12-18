source "https://rubygems.org"

# Local preview only: the deploy workflow builds with actions/jekyll-build-pages,
# which uses the same github-pages gem as GitHub's own Pages build.
#
#     bundle install
#     bundle exec jekyll serve
gem "github-pages", group: :jekyll_plugins
gem "webrick" # needed by `jekyll serve` on Ruby 3+

# Windows does not include zoneinfo files, so bundle the tzinfo-data gem
gem "tzinfo-data", platforms: [:mingw, :mswin, :x64_mingw, :jruby]

# Performance-booster for watching directories on Windows
gem "wdm", "~> 0.1.0" if Gem.win_platform?
