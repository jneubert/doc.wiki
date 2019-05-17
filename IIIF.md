## Infrastructure

Viewers normally require setting CORS headers. Apache obviously needs an `.htaccess` file one level above the manifest.json.



## Validator

* https://iiif.io/api/presentation/validator/service/

## Viewer demo services

* [Mirador instance](http://mirador.britishart.yale.edu/), Param manifest= supported; [Demo](http://projectmirador.org/demo/)
* [Tify](http://tify.sub.uni-goettingen.de/demo.html?manifest=https://manifests.sub.uni-goettingen.de/iiif/presentation/PPN857449303/manifest) Param manifest= can be adapted - only API v3 format supportet!


## Example manifests

* [static](https://iiif.manducus.net/manifests/exp/static.json)


## PM20 directory structure (draft)

On pm-opac:
```
{folder-hash}
  {folder-id}
    {document-hash}
      {document-id}
        PIC
          {image-file}
```

Virtual structure for IIIF:
```
{folder-hash}
  {folder-id}
    manifest.json
    {document-hash}
      {document-id}
        manifest.json
        {image-id}
          full
            {size}
              0
                default.jpg
```

Lean virtual structure for IIIF:
```
{folder-id}
  manifest.json
  {document-id}
    manifest.json
    {image-id}
      full
        {size}
          0
            default.jpg
```

Real structure for IIIF:
```
{folder-hash}
  {folder-id}
    .htaccess
    manifest.intern.json
    manifest.public.json
    {document-id}
      .htaccess
      manifest.json
      {image-id}
        .htaccess
        info.json
        thumb.jpg
```

Mapping via `{folder-id}/{document-id}/{image-id}/.htaccess`:

```
Rewrite 

```

