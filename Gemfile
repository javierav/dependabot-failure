source 'https://rubygems.org'

#
## RUBY VERSION
#
ruby file: '.ruby-version'

#
## SERVER
#
gem 'puma'

#
## RAILS
#
gem 'rails', '~> 8.0.2'

#
## DATABASE
#
gem 'mysql2'

#
## ASSETS
#
gem 'propshaft'
gem 'tailwindcss-rails', '< 4'

#
## LIBRARIES
#
gem 'active_model_serializers'
gem 'activerecord-import'
gem 'active_storage_base64'
gem 'active_storage_validations'
gem 'acts_as_list'
gem 'after_commit_everywhere'
gem 'airbrake'
gem 'auto_increment', github: 'javierav/auto_increment', branch: 'initial-proc'
gem 'aws-sdk-s3', require: false
gem 'bcrypt'
gem 'bootsnap', require: false
gem 'business_time'
gem 'cancancan', '3.6.1'
gem 'caxlsx'
gem 'caxlsx_rails'
gem 'database_cleaner-active_record'
gem 'flipper'
gem 'flipper-active_record'
gem 'fog-aws'
gem 'geocoder'
gem 'http'
gem 'httparty'
gem 'image_processing'
gem 'kaminari'
gem 'mini_magick'
gem 'mobility'
gem 'one_signal', github: 'famaex/onesignal-ruby', branch: 'feature/better-error'
gem 'paranoia', '~> 3.0'
gem 'postmark-rails'
gem 'pry-rails'
gem 'rack-attack'
gem 'rack-cors', require: 'rack/cors'
gem 'responders'
gem 'rqrcode'
gem 'rubyntlm'
gem 'ruby-vips'
gem 'rubyzip', '>= 1.2.1'
gem 'savon'
gem 'slack-ruby-client'
gem 'solid_cache'
gem 'solid_queue'
gem 'spanish_vat_validators'
gem 'strip_attributes'
gem 'tty-spinner'
gem 'validates_lengths_from_database'
gem 'wannme', github: 'famaex/wannme-ruby'
gem 'xsv'

#
## PDF generation
#
gem 'ferrum_pdf'
gem 'prawn', github: 'prawnpdf/prawn'
gem 'prawn-svg', '~> 0.35.1'
gem 'prawn-table'
gem 'wicked_pdf', github: 'mileszs/wicked_pdf', ref: '2bf120d'

group :development do
  gem 'bcrypt_pbkdf'
  gem 'bullet'
  gem 'listen'
  gem 'rubocop', require: false
end

group :test do
  gem 'pdf-reader'
  gem 'rspec_junit_formatter'
  gem 'rspec-mocks'
  gem 'webmock'
  gem 'with_env'
end

group :development, :test do
  gem 'awesome_print'
  gem 'byebug'
  gem 'knapsack'
  gem 'rspec-rails'
end

group :development, :test, :staging do
  gem 'factory_bot_rails'
  gem 'faker'
  gem 'rack-mini-profiler'
end

group :production, :staging do
  gem 'gelf'
  gem 'lograge'
end
