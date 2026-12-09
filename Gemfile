source "https://rubygems.org"

gem "jekyll", "~> 4.4"

group :jekyll_plugins do
  gem "jekyll-feed", "~> 0.18"
  gem "jekyll-seo-tag", "~> 2.9"
end

group :development, :test do
  gem "html-proofer", "~> 5.2" # link checks in test.sh and CI
  gem "webrick", "~> 1.9"      # needed by `jekyll serve` on Ruby 3+
end
