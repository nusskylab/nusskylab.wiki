[Thredded](http://thredded.org) is a forum engine which can be easily mounted onto an existing Rails project, or as a standalone application. In our case, we are using the former.

Most of the setup on our part involves tweaking the forum to best suit Skylab's needs. This guide cites the original instructions found on Thredded's [repo page](http://github.com/thredded/thredded) for your convenience.

## Installation

Add these gems to your Gemfile:
```
gem 'thredded', '~> 0.9.4'
gem 'backport_new_renderer', '~> 1.0.0'
```

Add the Thredded initializer to your parent app by running the install generator.
```
rails generate thredded:install
```

Copy emoji images to your public/emoji directory.
```
rake thredded:install:emoji
```

Thredded needs to know the base application User model name and certain columns on it. Configure these in the newly generated `thredded.rb` in `config/initializers`. 
```
# ==> User Configuration
# The name of the class your app uses for your users.
# By default the engine will use 'User' but if you have another name
# for your user class - change it here.
Thredded.user_class = 'User'

# User name column, used in @mention syntax and should be unique.
# This is the column used to search for users' names if/when someone is @ mentioned.
Thredded.user_name_column = :user_name

# ==> Permissions Configuration
# By default, thredded uses a simple permission model, where all the users can post to all message boards,
# and admins and moderators are determined by a flag on the users table.

# The name of the moderator flag column on the users table.
Thredded.moderator_column = :admin
# The name of the admin flag column on the users table.
Thredded.admin_column = :admin
```

Then, copy the migrations over to your parent application and migrate:
```
rake thredded:install:migrations db:migrate db:test:prepare
```

Mount the thredded engine in your routes file:
```
mount Thredded::Engine => '/forum'
```

## Layout
We use Thredded with our application layout by setting `Thredded.layout` in the initializer to `application/layouts`.

In this case, you will need to reference your paths/routes carefully and pull in thredded assets (styles and javascript):

### Reference your paths so that Thredded can find them

In your layout you will probably have links to other paths in your app (e.g. navigation links). For any url helpers (like `users_path` or `projects_path` or whatever) will need to have `main_app.` prefixed to them so that they can be found from thredded (`main_app.users_path` will work from both thredded and your app).

However if you don't want to update your layouts and partials, you can define methods automatically to delegate to the main_app's routes: See https://gist.github.com/timdiggins/bf6d09b28828a392198562c93554ad07. We recommend you do this alongside the following tweak:
```
// Line 44 of app/controllers/application_controller.rb

    if student && !student.is_pending && adviser.nil? && mentor.nil? && 
       admin.nil? 
      student_path(student.id) 
      main_app.student_path(student.id) 
    elsif student.nil? && adviser && mentor.nil? && admin.nil? 
      adviser_path(adviser.id) 
      main_app.adviser_path(adviser.id) 
    elsif student.nil? && adviser.nil? && mentor && admin.nil? 
      mentor_path(mentor.id) 
      main_app.mentor_path(mentor.id) 
    elsif student.nil? && adviser.nil? && mentor.nil? && admin 
      admin_path(admin.id) 
      main_app.admin_path(admin.id) 
    else 
      user_path(current_user.id) 
      main_app.user_path(current_user.id) 
    end 
  end 
```

### Add Thredded styles

In this case, you will also need to include Thredded styles and JavaScript into the application styles and JavaScript.

Add thredded styles to your application.scss: `@import "thredded";`

Thredded wraps the views in a container element that has a max-width and paddings by default. If your app layout already has a container element that handles these, you can remove the max-width and paddings from the Thredded one by adding this Sass snippet after `@import "thredded";`:
```
.thredded--main-container {
  // The padding and max-width are handled by the app's container.
  max-width: none;
  padding: 0;
  @include thredded-media-tablet-and-up {
    padding: 0;
  }
}
```

## Theming

The engine comes by default with a light and effective implementation of the views, styles, and javascript. Once you mount the engine you will be presented with a "themed" version of thredded.

### Styles

Thredded comes with a light Sass theme controlled by a handful of variables that can be found here: https://github.com/thredded/thredded/blob/master/app/assets/stylesheets/thredded/base/_variables.scss.

The `@import "thredded/thredded"` directive above will import thredded styles from "select2" from `select2-rails`).

Because the forum is 16:9 and too small when mounted with our app, we have a couple of variables to override here:
```
// application.scss
$thredded-base-font-size: 1.6rem;
$thredded-font-size-small: 1.5rem;
$thredded-base-line-height: 1.5;
$thredded-heading-line-height: 1.5;
$thredded-button-font-size: 1.25rem;
@import "thredded/thredded";

.thredded--main-container {
  // The padding and max-width are handled by the app's container.
  max-width: none;
  padding: 0;
  @include thredded-media-tablet-and-up {
    padding: 0;
  }

  a, p, li {
    font-family: inherit;
    font-size: 1.5rem;
  }
}

.thredded--messageboard--title {
  font-size: 1.5rem;
}

%thredded--nav-tabs--item--badge {
  font-size: 1.5rem;
}

.thredded--navigation--search {
  input[type="search"] {
    @include thredded-media-desktop-and-up {
      min-width: 15rem;
      font-size: 1.2rem;
    }
  }
}
```

## User profile page

Thredded does not provide a user's profile page, but it provides a partial for rendering the user's recent posts in your app's user profile page, which is at '/users'. Currently we provide a recent posts preview and a post count badge.
```
// views/users/show.html.erb
<div class="tab-content">
            <div role="tabpanel" class="tab-pane fade in active" id="user-details">
              <div class="col-sm-12">
                <br>
                  <h3>
                    <span>
                      Forum Contributions [<%= @user.thredded_user_detail.posts_count %>]
                    </span>
                  </h3>
                  <div class="jumbotron">
                    <p>
                      <%= Thredded::ApplicationController.render partial: 'thredded/users/posts', locals: { posts: Thredded.posts_page_view(scope: @user.thredded_posts.order_newest_first.limit(5), current_user: @user) } %>
                    </p>
                  </div>
              </div>
            </div>
...
```

The code above uses the `ApplicationController.render` method introduced in Rails 5. If you're using Rails 4, you will need to add the `backport_new_renderer` gem to use it, which we have installed in the beginning.

## Navbar

We are interested to add a link to our forum in the navbar. To allow only registered users to see this, define a method as such:
```
// controllers/application_controller.rb
def current_user_public?()
  return !(current_user_student? || current_user_adviser? || current_user_admin? || current_user_mentor?)
end
```

Add a constant '/forum' for recycling:
```
// controllers/application_controller.rb
def forum_path
  "/forum"
end
...
helper_method :forum_path
```

Add to all views in `views/shared/nav_headers`
```
// _general_nav_header_list.html.erb
<% if !current_user_public? %>
  <li><a href="<%= forum_path %>">Forum</a></li>
<% end %>

// _adviser and _admin_nav_header_list.html.erb
<li><a href="<%= forum_path %>">Forum</a></li>
```


***

We're all set! Let @njyjn know if anything.

_Last updated: 1/31/2017, 11.28am_