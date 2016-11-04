## Installation

- rpm for Hugo via https://copr.fedorainfracloud.org/coprs/spf13/Hugo/
- Additional yum package installs (required for `bundle install`)
```
  rubygem-bundler
  rubygem-bcrypt
  ruby-devel
  libicu-devel
  gcc-c++
  sqlite-devel
  file-devel
```

## Running

To access the server via its IP address:
```
  hugo server --bind 192.168.0.1 --baseURL http://192.168.0.1:1313
```
