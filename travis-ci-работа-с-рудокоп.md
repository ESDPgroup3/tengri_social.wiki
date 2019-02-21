Моя сборка разбита на travis -c i:

$ psql -c 'create database travis_ci_test;' -U postgres
psql: could not connect to server: No such file or directory
    Is the server running locally and accepting
    connections on Unix domain socket "/var/run/postgresql/.s.PGSQL.5432"?
Команда "psql -c" создает базу данных travis_ci_test; -U postgres "не удалось и вышел с 2 во время.

Я использую этот .travis.yml:

addons:
    postgresql: '10'
    apt:
        packages:
        - postgresql-10
        - postgresql-client-10

before_script:
    - psql -c 'create database travis_ci_test;' -U postgres
    - cp config/database.yml.travis config/database.yml

language: ruby

rvm:
    - 2.5.0

script:
    - bundle exec rails db:reset db:setup db:migrate RAILS_ENV=test
    - bundle exec rspec
    - bundle exec rubocop --config .rubocop.yml
ИЗМЕНИТЬ ПОСЛЕ РЕШЕНИЯ:

Я смог узнать, что случилось. Ниже приведено окончательное решение:

Во-первых: Трэвис не работает с postgres-10

Во-вторых: мне нужно удалить строку, которая создает новую базу данных.

services:
    - postgresql

addons:
    postgresql: '9.6'

before_script:
    - cp config/database.yml.travis config/database.yml

language: ruby

rvm:
    - 2.5.0

script:
    - bundle exec rails db:reset db:setup db:migrate RAILS_ENV=test
    - bundle exec rspec
    - bundle exec rubocop --config .rubocop.yml