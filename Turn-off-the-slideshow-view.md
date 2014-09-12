```ruby
  # app/controllers/catalog_controller.rb
  configure_blacklight do |config|
    config.view.delete(:slideshow)
  end
```