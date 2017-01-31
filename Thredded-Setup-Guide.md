[Thredded](thredded.org) is a forum engine which can be easily mounted onto an existing Rails project, or as a standalone application. In our case, we are using the former.

Most of the setup on our part involves tweaking the forum to best suit Skylab's needs. This guide cites the original instructions found on Thredded's [repo page](github.com/thredded/thredded) for your convenience.

## Installation

Add the gem to your Gemfile:
```
gem 'thredded', '~> 0.9.4'
```

Add the Thredded initializer to your parent app by running the install generator.
```
rails generate thredded:install
```

Copy emoji images to your public/emoji directory.
```
rake thredded:install:emoji
```

Thredded needs to know the base application User model name and certain columns on it. Configure these in the initializer installed with the command above.

Then, copy the migrations over to your parent application and migrate:
```
rake thredded:install:migrations db:migrate db:test:prepare
```

Mount the thredded engine in your routes file:
```
mount Thredded::Engine => '/forum'
```

## Layout
You can also use Thredded with your application (or other) layout by by setting Thredded.layout in the initializer.

In this case, you will need to reference your paths/routes carefully and pull in thredded assets (styles and javascript):

### Reference your paths so that Thredded can find them

In your layout you will probably have links to other paths in your app (e.g. navigation links). For any url helpers (like users_path or projects_path or whatever) will need to have main_app. prefixed to them so that they can be found from thredded (main_app.users_path will work from both thredded and your app).

However if you don't want to update your layouts and partials, you can define methods automatically to delegate to the main_app's routes: See https://gist.github.com/timdiggins/bf6d09b28828a392198562c93554ad07.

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

To override the styles, override the variables before importing Thredded styles, e.g.:
```
// application.scss
$thredded-brand: #9c27b0;
@import "thredded";
```

The `@import "thredded"` directive above will import thredded styles and the dependencies (currently just "select2" from select2-rails). If you already include your own styles for any of thredded dependencies, you can import just the thredded styles alone like this:
```
// application.scss
@import "thredded/thredded";
```

## User profile page

Thredded does not provide a user's profile page, but it provides a partial for rendering the user's recent posts in your app's user profile page. Here is how you can render it in your app:
```
<%= Thredded::ApplicationController.render partial: 'thredded/users/posts', locals: {
      posts: Thredded.posts_page_view(scope: user.thredded_posts.order_newest_first.limit(5),
                                      current_user: current_user) } %>
```

The user above is the user whose posts are rendered, and current_user is the user viewing the posts or nil. The policy scopes that limit the posts to the ones current_user can see are applied automatically.

The code above uses the `ApplicationController.render` method introduced in Rails 5. If you're using Rails 4, you will need to add the `backport_new_renderer` gem to use it.