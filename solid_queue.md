# Solid Queue (single db)

Solid queue is a backend framework for active jobs that stores the queue in a db. The gem gets automatically set up using multiple db. There are benefits to this but they only become relevant with bigger projects. In a single db you pay less for hosting because you only need one db. Additionally there is less to manage you only need to migrate, backup one db.

```yaml
# database.yml
development:
  <<: *default
  database: [application_name]_development
    
test:
  <<: *default
  database: [application_name]_test
    
production:
  <<: *default
  url: <%= ENV["DATABASE_URL"] %>

```

The next step will ensure that your database runs on one db
```rb
# config/environments/production.rb && develoment.rb

# Use Solid Queue in Development.
config.active_job.queue_adapter = :solid_queue
config.solid_queue.connects_to = { database: { writing: :primary } }
```
```rb
# config/puma.rb

plugin :solid_queue if ENV["SOLID_QUEUE_IN_PUMA"] || Rails.env.development?
```
After this you will copy the contents from db/queue_schema.rb. It is important that you only copy the table creates and their corresponding primary keys.
Then generate an empty migration with `bin/rails generate migration SolidQueue` then paste into the change function the contents and execute `bin/rails db:migrate`
