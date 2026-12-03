source 'https://rubygems.org'
git_source(:github) { |repo| "https://github.com/#{repo}.git" }

ruby file: '.ruby-version'

gem 'httparty', '~> 0.24.0'
gem 'jwt', '~> 2.7'
gem 'ostruct'
gem 'pdfkit', '~> 0.8.7'
gem 'puma', '~> 7.2.1'
gem 'rails', '~> 8.1.4.1'
gem 'sentry-rails', '~> 5.20.0'
gem 'sentry-ruby', '~> 5.20.0'
gem 'wkhtmltopdf-binary', '~> 0.12.6'

group :development, :test do
  # Call 'byebug' anywhere in the code to stop execution and get a debugger console
  gem 'byebug', platforms: [:mri, :mingw, :x64_mingw]
  gem 'pdf-reader'
  gem 'pry'
  gem 'pry-nav'
  gem 'pry-remote'
  gem 'readline'
  gem 'rspec_junit_formatter'
  gem 'rspec-rails', '~> 7.0.2'
  gem 'rubocop'
  gem 'rubocop-rspec'
  gem 'webmock', '>= 3.26.3'
end

group :development do
  gem 'listen'
end

group :test do
  gem 'pdf-inspector', require: 'pdf/inspector'
  gem 'simplecov'
  gem 'simplecov-console', require: false
end
