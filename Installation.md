This gem has many steps to install. Be careful when installing and keep calm.

Just follow an installation instruction step by step and everything will be fine!

**Installation process consist of 4 main steps:**

* [Gem Installation](#gem-installation)
* [Code Installation](#code-installation)
* [Tuning](#tuning)
* [Using](#using)

## Gem Installation

**1)** change your Gemfile

```ruby
# I use *awesome_nested_set* gem to provide threading for comments
# But you can use other nested set gem, for example:
# gem 'nested_set' (github.com/skyeagle/nested_set)
gem 'awesome_nested_set'

# I use haml for default views
# You can remove this dependancy,
# but you will should rewrite default views with your template engine
gem 'haml'

# finally, this gem
gem 'the_comments'
```

**2)** bundle

**3)** Create migration file with following generator.

```ruby
bundle exec rake the_comments_engine:install:migrations
```

<b>OPEN MIGRATION FILE AND FOLLOW AN INSTRUCTION</b>.

**4)** run migration

```ruby
bundle exec rake db:migrate
```

## Code Installation

**1)** Assets

*app/assets/javascripts/application.js*

```js
//= require the_comments
//= require the_comments_manage
```

*app/assets/stylesheets/application.css*

```css
*= require the_comments
```

**2)** Change your ApplicationController

```ruby
class ApplicationController < ActionController::Base
  include TheCommentsController::ViewToken
end
```

**3)** Run generator

```ruby
bundle exec rails g the_comments install
```

<b>OPEN EACH OF CREATED FILES AND FOLLOW INSTRUCTIONS</b>.

*List of created files:*

```ruby
config/initializers/the_comments.rb
app/controllers/comments_controller.rb
```

**4)** Run view generator for coping view files into your App

```ruby
bundle exec rails g the_comments:views views
```

*List of created directories with view files:*

```ruby
app/views/the_comments/*.haml
```

## Tuning

### User Model

```ruby
class User < ActiveRecord::Base
  include TheCommentsUser

  # Your implementation of role policy
  def admin?
    self == User.first
  end

  # Comments admin checking (simple example)
  def comments_admin?
    admin?
  end

  # Comments moderator checking (simple example)
  # Usually comment's holder should be moderator
  def comments_moderator? comment
    admin? || id == comment.holder_id
  end
end
```

### Any Commentable Model (Page, Blog, Article, User(!) ...)

Read more about **commentable_title**, **commentable_url** and **commentable_state** methods here: [Denormalization and Recent comments](#denormalization)

```ruby
class Blog < ActiveRecord::Base
  include TheCommentsCommentable

  def commentable_title
    # by default: try(:title) || TheComments.config.default_title
    # for example: "My first blog post"
    blog_post_name
  end

  def commentable_url
    # by default:  ['', self.class.to_s.tableize, self.to_param].join('/')
    # for example: "/blogs/1-my-first-blog-post"
    ['', self.class.to_s.tableize, slug_id].join('/')
  end

  def commentable_state
    # by default:  try(:state)
    # for example: "draft"
    # *ban_flag* -- it's can be filed of your Model
    self.ban_flag == true ? :banned : :published
  end
end
```

### Comment Model


```ruby
class Comment < ActiveRecord::Base
  include TheCommentsBase

  # Define comment's avatar url
  # Usually we use Comment#user (owner of comment) to define avatar
  # @blog.comments.includes(:user) <= use includes(:user) to decrease queries count
  # comment#user.avatar_url

  # Simple way to define avatar url
  def avatar_url
    hash = Digest::MD5.hexdigest self.id.to_s
    "http://www.gravatar.com/avatar/#{hash}?s=30&d=identicon"
  end

  # Define your filters for content
  # Expample for: gem 'RedCloth', gem 'sanitize'
  # your personal SmilesProcessor
  def prepare_content
    text = self.raw_content
    text = RedCloth.new(text).to_html
    text = SmilesProcessor.new(text)
    text = Sanitize.clean(text, Sanitize::Config::RELAXED)
    self.content = text
  end
end
```

## Using

### Commentable controller

```ruby
class BlogsController < ApplicationController
  def show
    @blog     = Blog.where(id: params[:id]).with_states(:published).first
    @comments = @blog.comments.with_state([:draft, :published]).nested_set
  end
end
```

### View

```ruby
%h1= @blog.title
%p=  @blog.content

= render partial: 'the_comments/tree', locals: { commentable: @blog, comments_tree: @comments }
```