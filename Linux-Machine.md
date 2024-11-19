First time
```
apt install ruby
apt-get install puma
git clone https://github.com/hectorcorrea/webdev-nutshell.git
cd webdev-nutshell

gem install sinatra rackup
```


After that
```
ruby hello.rb
```

Update [webdemo1.rb] to use port 80 and the active IP:

```
set :port, 80
set :bind, 'xxx.xxx.xxx.xxx'
```

and run it

```
ruby webdemo1.rb
```

Browse to http://xxx.xxx.xxx.xxx



Old steps for webrick (does not work in Ubuntu 24 anymore?)

```
apt install ruby
git clone https://github.com/hectorcorrea/webdev-nutshell.git
cd webdev-nutshell
gem install sinatra
gem install webrick
```

`gem install byebug` does not seem to work on Linux.
