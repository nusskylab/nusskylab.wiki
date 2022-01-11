
This is the recommended installation procedure in setup using Vagrant. 

_Tested by [Weng Kiat](github.com/wengkiat) as at June 10 2017._

_Tested by [Dian Hao](https://github.com/yapdianhao) as at March 14 2021._

# Prerequisites
For Windows:
1. Install [Vagrant](https://www.vagrantup.com/downloads.html) (version 2.2.6_x86_64)
2. Install [VirtualBox](https://www.virtualbox.org/wiki/Downloads) (version 6.0.6)

For Mac:
1. Install [Vagrant](https://www.vagrantup.com/downloads.html) (version 2.2.7)
2. Install [VirtualBox](https://www.virtualbox.org/wiki/Downloads) (version 6.1.26)

# Preparation
1. Clone NUSSkylab into your desired directory
```
cd path/to/your-desired-directory                                  # Change directory to the directory you want to clone
git clone https://github.com/nusskylab/nusskylab.git               # Clone NUSSkylab
```

2. Make sure you have installed [Vagrant](https://www.vagrantup.com/downloads.html) and [VirtualBox](https://www.virtualbox.org/wiki/Downloads). <br>Set up Vagrant.
```
cd path/to/nusskylab  #change directory into the directory of NUSSkylab                                                 
vagrant up            # creates the default user
```
Upon **vagrant up**, let it run while it sets up.

For **Mac OS** users, If this is your first time installing Virtualbox, or you had a recent update in your OS, you may encounter this error:

```
Bringing machine 'default' up with 'virtualbox' provider...
==> default: Clearing any previously set network interfaces...
There was an error while executing `VBoxManage`, a CLI used by Vagrant
for controlling VirtualBox. The command and stderr is shown below.

Command: ["hostonlyif", "create"]

Stderr: 0%...
Progress state: NS_ERROR_FAILURE
VBoxManage: error: Failed to create the host-only adapter
VBoxManage: error: VBoxNetAdpCtl: Error while adding new interface: failed to open /dev/vboxnetctl: No such file or directory
VBoxManage: error: Details: code NS_ERROR_FAILURE (0x80004005), component HostNetworkInterfaceWrap, interface IHostNetworkInterface
VBoxManage: error: Context: "RTEXITCODE handleCreate(HandlerArg *)" at line 95 of file VBoxManageHostonly.cpp
```

In this case, please shut down all VMs, reinstall VirtualBox and go to System Preferences > Security & Privacy Then hit the "Allow" button to let Oracle (VirtualBox) load. For more info, refer to this [link](https://stackoverflow.com/questions/21069908/vboxmanage-error-failed-to-create-the-host-only-adapter).


For **Windows** users, you may need to enable virtualization from your BIOS if you encounter a timeout when running vagrant up (the steps to do so vary from system to system).  If there's a timeout, in the nusskylab directory, open Vagrantfile with a text editor. Look for and add the line **vb.gui = true** so that it looks like this:
```
  config.vm.provider "virtualbox" do |vb|
    vb.name = "nusskylab"
    vb.memory = "1024"
    vb.gui = true
  end
```
This will bring up the VM GUI which may provide more information on the timeout.
<br><br>
&nbsp;
If you see a similar below error log upon completion of **vagrant up**, it means rails is installed and ready to go. <br>
**THIS IS AN ERROR RESULTING FROM TESTING THE VAGRANT FILE, IT WILL NOT AFFECT DEVELOPMENT.** <br>
**If there are other errors please raise an issue and we will look at it.**
```
==> default: /home/vagrant/.rbenv/versions/2.3.3/lib/ruby/gems/2.3.0/gems/devise-3.5.10/lib/devise/rails/routes.rb:489:in `raise_no_secret_key': Devise.secret_key was not set. Please add the following to your Devise initializer:
==> default:
==> default:   config.secret_key = '912d57f7ce2672164ad1ba1cbfebf9210bcdb8a0bded6a02fb150d20d8a8d1848cf94dec7fbd13ed7544df794df5477956eb86da75a624d80a4320333b5244f2'
==> default:
==> default: Please ensure you restarted your application after installing Devise or setting the key.
```
Note that the secret key shown will differ from here. Use the one that you see on your machine.
Copy the secret key from the above error into 
config/initializers/devise.rb 
```
config.secret_key = '912d57f7ce2672164ad1ba1cbfebf9210bcdb8a0bded6a02fb150d20d8a8d1848cf94dec7fbd13ed7544df794df5477956eb86da75a624d80a4320333b5244f2'
```
config/secrets.yml.
```
development:
  secret_key_base: '912d57f7ce2672164ad1ba1cbfebf9210bcdb8a0bded6a02fb150d20d8a8d1848cf94dec7fbd13ed7544df794df5477956eb86da75a624d80a4320333b5244f2'
```

&nbsp;
<br> Run **vagrant provision** 
```
vagrant provision #ensure you are in the same directory that you run vagrant up
```
&nbsp;
Below shows part of the log you should see if **vagrant provision** is successful
```
==> default: == 20150404163930 CreateUsers: migrating ======================================
==> default: -- create_table(:users)
==> default:    -> 0.0137s
==> default: == 20150404163930 CreateUsers: migrated (0.0137s) =============================
==> default: == 20150405062257 CreateStudents: migrating ===================================
==> default: -- create_table(:students)
==> default:    -> 0.0064s
==> default: -- add_foreign_key(:students, :users)
==> default:    -> 0.0042s
==> default: == 20150405062257 CreateStudents: migrated (0.0108s) ==========================
==> default: == 20150405062431 CreateMentors: migrating ====================================
==> default: -- create_table(:mentors)
==> default:    -> 0.0059s
==> default: -- add_foreign_key(:mentors, :users)
```
When running `vagrant provision`, this message may be shown. More information in section 5.
```
    default: To see why this extension failed to compile, please check the mkmf.log which can
    default: be found here:
    default:
    default: /home/vagrant/.rbenv/versions/2.3.3/lib/ruby/gems/2.3.0/extensions/x86_64-linux/2.3.0-static/pg-0.18.4/mkmf.log
    default:
    default: extconf failed, exit code 1
    default:
    default: Gem files will remain installed in
    default: /home/vagrant/.rbenv/versions/2.3.3/lib/ruby/gems/2.3.0/gems/pg-0.18.4 for
    default: inspection.
    default: Results logged to
    default: /home/vagrant/.rbenv/versions/2.3.3/lib/ruby/gems/2.3.0/extensions/x86_64-linux/2.3.0-static/pg-0.18.4/gem_make.out
    default:
    default: An error occurred while installing pg (0.18.4), and Bundler cannot continue.
    default: Make sure that `gem install pg -v '0.18.4' --source 'https://rubygems.org/'`
    default: succeeds before bundling.
    default:
    default: In Gemfile:
    default:   pg
    default: Inserting dummy tokens to run rails
    default: Inserting Keys!
    default: Keys Successfully Inserted
    default: Populating rails databases
    default: bundler: failed to load command: rake (/home/vagrant/.rbenv/versions/2.3.3/bin/rake)
    default: Bundler::GemNotFound: Could not find rake-13.0.1 in any of the sources
```
3. Start development with vagrant.
```
cd path/to/nusskylab
vagrant ssh
cd /vagrant
```
4. Run the server on `0.0.0.0` <br>
Make sure you are in the directory /vagrant after ssh into vagrant.
```
rails server -b 0.0.0.0
```
&nbsp;
You should see the log below if rails is running successfully
```
=> Booting Puma
=> Rails 4.2.2 application starting in development on http://0.0.0.0:3000
=> Run `rails server -h` for more startup options
=> Ctrl-C to shutdown server
Puma 2.11.3 starting...
* Min threads: 0, max threads: 16
* Environment: development
* Listening on tcp://0.0.0.0:3000
```
On your browser visit `localhost:3000` to access Skylab. 

If you have the error message earlier when running `vagrant provision`, it is likely that you are unable to run `rails s -b 0.0.0.0`. A message will appear to ask you to run `bundle install`, but after running it, this message will appear:
```
To see why this extension failed to compile, please check the mkmf.log which can be found here:

  /home/vagrant/.rbenv/versions/2.3.3/lib/ruby/gems/2.3.0/extensions/x86_64-linux/2.3.0-static/pg-0.18.4/mkmf.log

extconf failed, exit code 1

Gem files will remain installed in /home/vagrant/.rbenv/versions/2.3.3/lib/ruby/gems/2.3.0/gems/pg-0.18.4 for inspection.
Results logged to /home/vagrant/.rbenv/versions/2.3.3/lib/ruby/gems/2.3.0/extensions/x86_64-linux/2.3.0-static/pg-0.18.4/gem_make.out

An error occurred while installing pg (0.18.4), and Bundler cannot continue.
Make sure that `gem install pg -v '0.18.4' --source 'https://rubygems.org/'` succeeds before bundling.

In Gemfile:
  pg
```

By refering to the [server setup guide](https://github.com/nusskylab/nusskylab/wiki/Server-Setup-Guide), the solution is to run the commands below:

`sudo yum install postgresql-server`. A prompt may pop up to ask if this is the correct version. Hit `y` and proceed.

`sudo yum install postgresql-devel`. Same prompt may appear. Hit `y` and proceed.

`sudo postgresql-setup initdb`

`sudo systemctl start postgresql`

`sudo systemctl enable postgresql`

`sudo -i -u postgres`. This command will open a bash terminal.

`psql -c "create user nusskylab with createdb login password 'nusskylab';"`. Type this command into the bash terminal.

`exit`

`sudo sed -i 's/peer/md5/g' /var/lib/pgsql/data/pg_hba.conf`

`sudo systemctl restart postgresql`

Then, add requirements for particular gems.

`sudo yum install xorg-x11-server-Xvfb`

`sudo yum install qtwebkit-devel`

`sudo ln -s /usr/lib64/qt4/bin/qmake /usr/bin/qmake`

`curl --silent --location https://rpm.nodesource.com/setup_5.x | sudo bash -`

`sudo yum -y install nodejs`

Navigate to the cloned app folder with `cd app` and run `bundle install` for installing all gems. 

If you see an error similar to "Retrying fetcher due to error (2/4): Bundler::Fetcher::CertificateFailureError Could not verify the SSL certificate for https://rails-assets.org/.", run `export BUNDLE_SSL_VERIFY_MODE=0` and then `bundle install`.

Afterwards, setup the database by first changing the configuration for database in config/database.yml to match with your Postgres super user credentials(you can use manually create 3 databases for one user and use that user's credentials and omit the db:create step) and run:

```
bundle exec rake db:create
bundle exec rake db:migrate
```
5. Sync local folders with vagrant folders so you can make changes locally or in vagrant <br>
**It is recommended to make changes and git pushes locally and use vagrant environment to test your changes since you do not have rails or rake locally**<br>
**Run the rsync-auto command below and your local changes will be immediately changed in vagrant as well, allowing you to test in vagrant whilst making changes locally**


```
Open a new terminal tab
cd path/to/nusskylab   
vagrant rsync-auto     #run the command to sync vagrant folders to the local folder
```
&nbsp;
If rsync is running, you should see the log below in your terminal
```
==> default: Doing an initial rsync...
==> default: Rsyncing folder: /Users/wengkiat/webprojects/nusskylab/ => /vagrant
==> default:   - Exclude: [".vagrant/", ".git/"]
==> default: Watching: /Users/wengkiat/webprojects/nusskylab
```
ℹ️ Changed files do not sync from the vagrant folder to the local folder, quote from [documentation](https://www.vagrantup.com/docs/synced-folders/rsync.html):

`
The rsync synced folder does a one-time one-way sync from the machine running to the machine being started by Vagrant.
`

# Using Skylab as the first user, configuring as first admin
1. Injecting the first user into the database <br />
We are going to inject a user into the database via the rails console. Enter the command `rails c` to open the rails console.
2. Initialize the user object <br />
`user = User.new` <br />
This command will create a new user. The below will be the output:
```
=> #<User id: nil, email: "", uid: nil, user_name: nil, created_at: nil, updated_at: nil, 
encrypted_password: "", reset_password_token: nil, reset_password_sent_at: nil, remember_created_at: nil, 
sign_in_count: 0, current_sign_in_at: nil, last_sign_in_at: nil, current_sign_in_ip: nil, last_sign_in_ip: 
nil, provider: 0, github_link: "", linkedin_link: "", blog_link: "", program_of_study: 0, self_introduction:
"", matric_number: "">
```
3. Assign the user id <br />
`user.id = 1` <br />
This will assign the new user's id. Enter the command `user` to verify that the field `id` is being initialized to 1.

4. Assign the user name <br />
`user.user_name = 'nusskylabuser'`, for example. You can enter your name, but make sure the quotation marks (string) is included.

5. Assign the user email <br />
`user.email = 'nusskylab@u.nus.edu'`, for example.

6. Assign the user password <br />
 `user.password = 'nusskylab'`. Enter any password you like, but make sure it is at least 6 characters.

7. Save the user <br />
`user.save!` will save the user into the database. Stop the rails console with `ctrl D`.

8. Insert the user into the admins database <br />
Often developers need the admin role during development to test on admin role features. Therefore, it is necessary to insert the first user as an admin. Perform these in vagrant:
- First, start the PostgreSQL console. <br />
`psql nusskylab -d nusskylab_dev`
- View your user id that you injected in the above steps <br />
`SELECT * FROM USERS;`
- Create new entry in `nusskylab_dev` database, `admins` table. Replace `id` with your `id` (which is the number indicated by the "id" column).
```
INSERT INTO admins VALUES (1, **id** , current_timestamp, current_timestamp, extract(year from current_date));
```

