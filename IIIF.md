IIIF with Apache and generated static files.


## PM20

PM20 has c. 2m digitized pages as jpg images in three different resolutions, organized in about 25,000 folders. Previously located at http://webopac.hwwa.de/pressemappe20 (internally `pm-opac`). Since 2022-01 moved to https://pm20.zbw.eu.



### Structure for persistent URIs

#### Common prefix

`http://purl.org/pressemappe20/folder/`

#### Collection

`{collection}`   # (co|pe|sh|wa) for company/persons/subject/wares archive

#### Folder

`{collection}/{folder-nk}`   # folder-nk = numerical key, e.g. "000012" or "141113,161612"

#### Document

`{collection}/{folder-nk}/{document-id}`   # document-id = numerus currens for doc wthin folder

#### Page

`{collection}/{folder-nk}/{document-id}/{page-no}`   # page-no = numerus currens for page wthin document, starting with 1

#### Mapping/implementation

The URIs are mapped 1:1 to `https://pm20.zbw.eu/folder` by Purl and to
implementation-specific URLs via Apache Rewrite rules
([RewriteMap](https://httpd.apache.org/docs/2.4/rewrite/rewritemap.html) is
currently not used). The Purl URIs are published for citations. Folder URIs are
resolved via content negotiation to language-specific html files. Document and
page URIs are resolved to IIIF viewer URLs addressing a manifest and a specific
canvas. Manifest files exist in a "public" and "intern" version due to
intellectual property rights restrictions. All inner linking within the
application is done by URLs pointing to files under `https://pm20.zbw.eu`.


### Directory structure (draft)

Physical structure (as copied from `pm-opac`):

```
{collection}
  {folder-hash}
    {folder-nk}
      {document-hash}       # for sh and wa, hash1/nk1/hash2/nk2
        {document-id}
          PIC
            {image-file}    # _[ABC].jpg, includes image id, starting with 0
```

Virtual structure for IIIF:

```
{collection}
  {folder-nk}
    manifest.json
    {document-id}
      manifest.json
      {page-no}             # starting with 1
        full
          {size}            # defaults to "max"
            0
              default.jpg
```

Real structure for IIIF (limit 65,000 sub-dirs for ext4 - under
folder/{collection} max 12,000 sub-dirs; db 'institution' row count 62,255)

```
iiif
  folder
    {collection}
        {folder-nk}
          .htaccess
          intern.manifest.json    # via rewrite rule
          public.manifest.json    # via rewrite rule
          {document-id}
            {page-no}             # starting with 1
              .htaccess
              info.json
              thumb.jpg
```


The file `{collection}/{folder-nk}/{document-id}/{page-no}/.htaccess` is used
for mapping virtual IIIF image URLs to working URLs to physical files (in
different resolutions).

### Implementation in Presentation API 3.0

The implementation is not based on tiles, but just on the existing image
files in different resolutions, which are provided by a level0 compliant
Imageservice3 via Apache (rewrite rules to physical files).

#### Examples

* Schluchseewerk AG
[manifest.json](https://pm20.zbw.eu/iiif/folder/co/019784/manifest.json),
[example info.json](https://pm20.zbw.eu/iiif/folder/co/019784/00001/0000/info.json),
[example .htaccess](https://pm20.zbw.eu/iiif/folder/co/019784/00001/0000/example_htaccess.txt).
View with
[Universal Viewer](https://universalviewer.io/examples/#?manifest=https://pm20.zbw.eu/iiif/folder/co/019784/manifest.json),
[Mirador3](https://pm20.zbw.eu/mirador/?manifestId=https://pm20.zbw.eu/iiif/folder/co/019784/manifest.json).
* Ernst Abbe
[manifest.json](https://pm20.zbw.eu/iiif/folder/pe/000012/manifest.json).
View with
[Universal Viewer](https://universalviewer.io/examples/#?manifest=https://pm20.zbw.eu/iiif/folder/pe/000012/manifest.json),
[Mirador3](https://pm20.zbw.eu/mirador/?manifestId=https://pm20.zbw.eu/iiif/folder/pe/000012/manifest.json).
* Irak : Bagdadbahn
[manifest.json](https://pm20.zbw.eu/iiif/folder/sh/141113,161612/manifest.json).
View with
[Universal Viewer](https://universalviewer.io/examples/#?manifest=https://pm20.zbw.eu/iiif/folder/sh/141113,161612/manifest.json),
[Mirador3](https://pm20.zbw.eu/mirador/?manifestId=https://pm20.zbw.eu/iiif/folder/sh/141113,161612/manifest.json).


### Previous experimental implementation in 2.x

#### Examples

Schluchseewerk AG
[manifest.json](https://zbw.eu/beta/tmp/co/019784/manifest.json),
[example info.json](https://zbw.eu/beta/tmp/co/019784/00001/0001/info.json),
[example .htaccess](https://zbw.eu/beta/tmp/co/019784/00001/0001/example_htaccess.txt).

View with
[Mirador](https://mirador.toolforge.org/?manifest=https://zbw.eu/beta/tmp/co/019784/manifest.json),
[Universal Viewer](https://universalviewer.io/examples/#?manifest=https://zbw.eu/beta/tmp/co/019784/manifest.json),
[Tify](https://tify.sub.uni-goettingen.de/demo.html?manifest=https://zbw.eu/beta/tmp/co/019784/manifest.json).


## Validators

* https://iiif.io/api/presentation/validator/service/
* https://iiif.io/api/image/validator/

## Viewer demo services

* [Universal Viewer](https://universalviewer.io/examples/#) Param ?manifest= supported 
* [Mirador 2 instance](https://mirador.britishart.yale.edu/) Param manifest= supported; [Demo](https://projectmirador.org/demo/)
* [Tify](https://tify.sub.uni-goettingen.de/demo.html?manifest=https://manifests.sub.uni-goettingen.de/iiif/presentation/PPN857449303/manifest) Param manifest= can be adapted - API v3 not supported [#83](https://github.com/tify-iiif-viewer/tify/issues/83)!
* see also [formatter list at Wikidata property](https://www.wikidata.org/wiki/Property:P6108#P3303)

## Infrastructure

Browsers/Viewers normally require having CORS headers set. Apache obviously needs an `.htaccess` file at least one level above the manifest.json.
```
Header add Access-Control-Allow-Origin "*"
Header add Access-Control-Allow-Headers "origin, x-requested-with, content-type"
Header add Access-Control-Allow-Methods "PUT, GET, POST, DELETE, OPTIONS"
```


## Weblinks

* [IIIF Cookbook](https://iiif.io/api/cookbook/)
* [SimpleAnnotationServer](https://github.com/glenrobson/SimpleAnnotationServer)
* [IIIF Newspapers](https://dev.llgc.org.uk/wiki/index.php?title=IIIF_Newspapers) (National library of Wales)
* static
  * [Simplest Manifest - single image file](https://iiif.io/api/cookbook/recipe/0001-mvm-image/manifest.json) (IIIF Cookbook), [example manifest](https://iiif.manducus.net/manifests/exp/static.json) (Leander Seige)
  * [IIIF without an image server? No problem! (Simeon Warner, 2017)](https://www.slideshare.net/simeonwarner/iiif-without-an-image-server)
    * [Mandelbrot demo](https://zimeon.github.io/iiif-static-mandlebrot/)
  * [Generating static tiles](https://training.iiif.io/iiif-online-workshop/day-two/image-servers/static-tiles.html)
  * [Scaling IIIF Image Tiling in the Cloud (Virginia Tech, 2020)](https://journal.code4lib.org/articles/14933)
  * [Image API 3.0: escribe implementation with static web resources](https://iiif.io/api/image/3.0/change-log/#310-describe-implementation-with-static-web-resources)

* [IIIF Presentation 3.0 Manifest examples (including A/V examples)](https://docs.google.com/document/d/1SZWv4GsSF80zkvM3O7KCm5clpDH8PtK68ZDLXJ-z7MQ/edit)
* Mirador
** [Config settings](https://github.com/ProjectMirador/mirador/blob/master/src/config/settings.js)

