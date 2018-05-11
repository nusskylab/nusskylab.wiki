resolve #560 
add fixture data

to load db with fixture data
```
bundle exec rake db:fixtures:load RAILS_ENV="development"
```

![screenshot 30](https://user-images.githubusercontent.com/19604232/36947729-e9befa0c-200a-11e8-828a-1f78da35906f.png)

database is now populated with fixture data

![screenshot 20](https://user-images.githubusercontent.com/19604232/36947739-fc181fc6-200a-11e8-97e6-0732b30c3ded.png)
![screenshot 21](https://user-images.githubusercontent.com/19604232/36947740-fc4597b2-200a-11e8-892d-713b2a0755f0.png)
![screenshot 22](https://user-images.githubusercontent.com/19604232/36947741-fc726bfc-200a-11e8-80cf-7850fefd5ecd.png)
Shows up under "Users and roles" tab

these are the guides I used
<a href="http://guides.rubyonrails.org/testing.html"> ROR Testing guide </a>
<a href="http://api.rubyonrails.org/v5.1.5/classes/ActiveRecord/FixtureSet.html">ROR fixture api</a>
<a href="http://www.seanbehan.com/rails-fixtures-using-the-right-timestamp/"> Loading fixture and timestamp</a>
<a href="http://api.rubyonrails.org/classes/Time.html#method-i-to_s"> Time api</a>
