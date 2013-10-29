* [My hopes about comments system](#my-hopes-about-comments-system)
* [What's wrong with other gems?](#whats-wrong-with-other-gems)
* [Comments, User#comments & ComComs](#comments-posted-comments-comcoms)
* [Denormalization and Recent comments](#denormalization)
* [Recent comments building](#recent-comments-building)
* [AntiSpam system](#antispam-system)
* [Customization](#customization)
* [User methods](#user-methods)
* [Commentable methods](#commentable-methods)
* [Online Support](#online-support)
* [About author](#about-author)
* [What about specs?](#what-about-specs)

### My hopes about comments system

* Open comments for everybody (by default). *I hate user registration*
* Polymorphic comments for any AR Model
* Threading for comments (can be plain comments list)
* Cache counters for commentable objects and User
* Moderation for comments and simple Admin UI
* Spam traps instead Captcha. *I hate Captcha*
* Denormalization for fast and Request-free Recent comments building
* Ready for external content filters (<b>sanitize</b>, <b>RedCloth</b>, <b>Markdown</b>, etc)
* Highlighting and Jumping to comment via anchor
* Ready for Rails4 (and Rails::Engine)
* Ready for JQuery 1.9+
* Delete without destroy

### What's wrong with other gems?

Just look at [Ruby-Toolbox](https://www.ruby-toolbox.com/categories/rails_comments). What we can see?

* [Acts as commentable with threading](https://github.com/elight/acts_as_commentable_with_threading) - so, guys, where is the render helper for the tree? There is no helper! Should  I make render helper for tree by myself? Nooooo!!! I'm so sorry, but I can't use this gem. 
* [acts_as_commentable](https://github.com/jackdempsey/acts_as_commentable) - so, I can see code for models. But I can't see code for controllers and views. Unfortunately, there is no threading. It's not enough for me.
* [opinio](https://github.com/Draiken/opinio) - looks better, but there is no threading. I want to have more!
* [has_threaded_comments](https://github.com/aarongough/has_threaded_comments) - Nice work! Nice gem! Models, controllers, views, view helper for tree rendering! **But**, last activity 2 years ago, I need few features, I think - I can make it better.

![TheComments](https://raw.github.com/the-teacher/the_comments/master/docs/the_comments.jpg)

## Comments, User#comments, ComComs

### User#comments

**@user.comments** (has_many)

Set of comments, where current user is owner (creator).

```ruby
@my_comments = @user.comments # => [comment, comment, ...]

@comment =  @my_comments.first
@user.id == @comment.user_id # => true
```

### Comments

**@commentable.comments** (has_many)

Set of comments for this commentable object

```ruby
@comments = @blog.comments # => [comment, comment, ...]

@comment = @comments.first
@comment.commentable_id   == @blog.id # => true
@comment.commentable_type == 'Blog'   # => true
```

<b>(!) Attention:</b>  User Model can be commentable object too!

```ruby
@comments = @user.comments # => [comment, comment, ...]

@comment = @comments.first
@comment.commentable_id   == @user.id  # => true
@comment.commentable_type == 'User'    # => true
```

### ComComs (COMments of COMmentable objects)

**@user.comcoms**  (has_many)

Set of All <b>COM</b>ments of All <b>COM</b>mentable objects of this User

```ruby
@comcoms = @user.comcoms # => [comment, comment, ...]

@comcom  =  @comcoms.first
@user.id == @comcom.holder_id  # => true
```

**Comment#holder_id** should not be empty. Because we should to know, who is moderator of this comment.

```ruby
@user.id == @comment.holder_id # => true
# => This user should be MODERATOR for this comment
```

## Denormalization

For building of Recent comments list (for polymorphic relationship) we need to have many additional requests to database. It's classic problem of polymorphic comments.

I use denormalization of commentable objects to solve this problem.

My practice shows - We need 3 denormalized fields into comment for (request-free) building of recent comments list:

<img src="https://raw.github.com/the-teacher/the_comments/master/docs/the_comments_view_5.gif" alt="the_comments">

* **Comment#commentable_title** - for example: "My first post about Ruby On Rails"
* **Comment#commentable_url** - for example: "/posts/1-my-first-post-about-ruby-on-rails"
* **Comment#commentable_state** - for example: "draft"

That is why any **Commentable Model should have few methods** to provide denormalization for Comments.

## Recent comments building

Denormalization makes building of Recent comments (for polymorphic relationship) very easy!

Controller:

```ruby
@comments = Comment.with_state(:published)
                   .where(commentable_state: [:published])
                   .order('created_at DESC')
                   .page(params[:page])
```

View:

```ruby
- @comments.each do |comment|
  %div
    %p= comment.commentable_title
    %p= link_to comment.commentable_title, comment.commentable_url
    %p= comment.content
```

### AntiSpam system

**1) Moderation**

**2) User agent must have:**

* Cookies support
* JavaScript and Ajax support

_Usually spambots not support Cookies and JavaScript_

**3) Comment form mast have:**

* fake (hidden via css) fields

_Usually spambots puts data in fake inputs_

**4) Trap via time:**

* User should be few seconds on page, before comment sending (by default 5 sec)

_Usually spambots works faster, than human. We can try to use this feature of behavior_

