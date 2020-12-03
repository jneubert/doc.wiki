IIIF with Apache and generated static files.

## Infrastructure

Browsers/Viewers normally require having CORS headers set. Apache obviously needs an `.htaccess` file at least one level above the manifest.json.
```
Header add Access-Control-Allow-Origin "*"
Header add Access-Control-Allow-Headers "origin, x-requested-with, content-type"
Header add Access-Control-Allow-Methods "PUT, GET, POST, DELETE, OPTIONS"
```


## Validator

* https://iiif.io/api/presentation/validator/service/
* https://iiif.io/api/image/validator/

## Viewer demo services

* [Mirador instance](http://mirador.britishart.yale.edu/) Param manifest= supported; [Demo](http://projectmirador.org/demo/)
* [Tify](http://tify.sub.uni-goettingen.de/demo.html?manifest=https://manifests.sub.uni-goettingen.de/iiif/presentation/PPN857449303/manifest) Param manifest= can be adapted - only API v3 format supported!
* [Universal Viewer](http://universalviewer.io/examples/#) Param ?manifest= supported 


## Example manifests

* [static](https://iiif.manducus.net/manifests/exp/static.json)


## PM20

PM20 has jpg images in three different resolutions on an [external server](http://webopac.hwwa.de/pressemappe20), furtheron called `pm-opac`.

### Directory structure (draft)

On `pm-opac`:
```
{some-root}
  {folder-hash}
    {folder-id}
      {document-hash}
        {document-id}
          PIC
            {image-file}
```

Virtual structure for IIIF:
```
{collection-id}
  {folder-id}
    manifest.json
    {document-id}
      manifest.json         # todo
      {page-id}
        full
          {size}
            0
              default.jpg
```

Real structure for IIIF (requires filesystem like ext3/ext4 with support large directories)
```
{collection-id}
  {folder-id}
    .htaccess
    manifest.intern.json    # todo
    manifest.public.json    # todo
    {document-id}
      .htaccess
      manifest.json         # todo
      {page-id}
        .htaccess
        info.json
        thumb.jpg
```

`{collection-id}/{folder-id}/{document-id}/{page-id}/.htaccess` is used for mapping virtual to real URL on `pm-opac`.


### Examples

Schluchseewerk AG
[manifest.json](http://zbw.eu/beta/tmp/co/019784/manifest.json),
[example info.json](http://zbw.eu/beta/tmp/co/019784/00001/0000/info.json),
[example .htaccess](http://zbw.eu/beta/tmp/co/019784/00001/0000/example_htaccess.txt).

View with
[Mirador](http://mirador.britishart.yale.edu/?manifest=http://zbw.eu/beta/tmp/co/019784/manifest.json),
[Universal Viewer](http://universalviewer.io/examples/#?manifest=http://zbw.eu/beta/tmp/co/019784/manifest.json),
[Tify](http://tify.sub.uni-goettingen.de/demo.html?manifest=http://zbw.eu/beta/tmp/co/019784/manifest.json).


## Weblinks

* [IIIF Cookbook](https://iiif.io/api/cookbook/)
* [SimpleAnnotationServer](https://github.com/glenrobson/SimpleAnnotationServer)

