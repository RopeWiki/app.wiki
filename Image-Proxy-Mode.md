Ropewiki has roughly 70GB of uploaded files. Mostly photos, but also kml and pdf files.

This is a lot of disk space to use when running a local developement server. So instead there's a method to avoid needing these files locally.

## Proxying image requests to production

By setting the `DEV_IMAGE_PROXY_MODE` envvar, two things will happen:

 - mediawiki will be configured to generate image URLs pointing to the production site. This handles any images mediawiki knows about (i.e. they were uploaded as files).

```php
$wgUploadPath = "https://ropewiki.com/images/";
$wgThumbPath = "https://ropewiki.com/images/thumb";
$wgGenerateThumbnailOnParse = false;
```

 - the reverse proxy will be configured to intercept requests to `/images` and proxy them to production. This handles any images which have hard-coded paths mediawiki doesn't know about.

### Caveats
This approach is read-only. If you attempt to modify or upload files, it will fail.