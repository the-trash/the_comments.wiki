## Customization

You can use **generators** for copy files into your Application. After that you can customize almost everything

Generators list:

```ruby
bundle exec rails g the_comments --help
```

Copy View files for customization:

```ruby
bundle exec rails g the_comments:views assets
bundle exec rails g the_comments:views views
```

Copy Helper file for tree customization:

For more info read [TheSortableTree doc](https://github.com/the-teacher/the_sortable_tree)

```ruby
bundle exec rails g the_comments:views helper
```