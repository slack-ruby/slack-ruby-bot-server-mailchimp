source 'https://rubygems.org'

case ENV['DATABASE_ADAPTER']
when 'mongoid'
  gem 'json', ENV.fetch('JSON_VERSION', '>= 0')
  gem 'kaminari-mongoid'
  gem 'mongoid', ENV['MONGOID_VERSION'] || '~> 9.1'
  gem 'mongoid-scroll'
when 'activerecord'
  gem 'activerecord', ENV['ACTIVERECORD_VERSION'] || '~> 8.1'
  gem 'json', ENV.fetch('JSON_VERSION', '>= 0')
  gem 'otr-activerecord'
  gem 'pagy_cursor'
  gem 'pg'
when nil
  warn "Missing ENV['DATABASE_ADAPTER']."
else
  warn "Invalid ENV['DATABASE_ADAPTER']: #{ENV['DATABASE_ADAPTER']}."
end

gemspec

group :development, :test do
  gem 'bundler'
  gem 'database_cleaner'
  gem 'fabrication'
  gem 'faker'
  gem 'rack-test'
  gem 'rake'
  gem 'rspec'
  gem 'rubocop', '~> 1.92'
  gem 'vcr'
  gem 'webmock'
end
