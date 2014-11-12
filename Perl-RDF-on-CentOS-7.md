### Installation

- Install cpanminus
```
    yum install install perl-App-cpanminus
```
- Install precompiled modules, where installation fails
```
    yum install perl-XML-SAX perl-Test-MockModule
```
- Install RDF modules
```
    cpanm RDF::Trine
    cpanm RDF::Helper
    cpanm Test::RDF
```

### Redland installation

Relativly up-to-date versions!
```
yum install redland rasqal rasqal-devel raptor2 redland-devel redland-psql swig
```
Perl bindings must be installed separately:
```
cd /opt
git clone git://github.com/dajobe/redland-bindings.git
cd redland-bindings
aclocal; autoheader; automake --add-missing; autoconf
./configure
make
make check
make install
cd perl
make
make check
make install
```

### Python rdflib installation

```
easy_install rdflib
```