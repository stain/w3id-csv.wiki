**Draft**

Any folder can contain a `rules.csv` files. The `.htaccess` in the same folder will be generated/modified, if:

1. There is no `.htaccess` already
2. or the `.htaccess` contains a `## DO NOT EDIT` comment

## rules.csv format

The rules.csv contains a series of URL patterns, using `"` as quote symbol, `,` as separator and `#` as comment. 

The first row MUST be the header row, starting with:

    "src","dest","statuscode","mediatype"

Any additional columns are ignored and may be used for metadata (e.g. `"comment"`).

The column `"statuscode"` is optional, the default is `"302"` (Found)

The column `"mediatype"` is optional, the default is `""` (no content negotitation)

The `src` column contains the path that should be matched, relative to the current directory. The path MUST NOT start with `/` or `./`. The empty string can be used to match the folder root.

Example (`/example/rules.csv`) contains:

```csv
"src","dest","statuscode","mediatype"
"","http://example.com/home","301",""
"me","http://example.com/about-me.html","303","text/html"
"me","http://example.com/about-me.jsonld","303","application/ld+json"
"sub/folders/allowed","http://example.com/flat.html","302",""
"^blog/(.*)/","http://example.com/blog/post/$1/","302",""
```

As a table:

src | dest | statuscode | mediatype |
----| ---- | ---------- | --------- |
    | http://example.com/home | 301 | |
| me | http://example.com/about-me.html| 303 | text/html |
| me | http://example.com/about-me.jsonld| 303 | application/ld+json |
| sub/folders/allowed | http://example.com/flat.html | 302 | |
| ^blog/(.*)$ | http://example.com/blog/post/$1/ | 307 | |

The first entry redirects https://w3id.org/example/ to http://example.com/home using a HTTP status `301 Moved Permamently`

Second row redirects https://w3id.org/example/me to http://example.com/about-me.html, this time using HTTP status `303 See Other`, if the client requests `Accept: text/html`.

Third row redirects https://w3id.org/example/me to http://example.com/about-me.jsonld, this time using HTTP status `303 See Other`, if the client requests `Accept: application/ld+json`.

Fourth row redirects https://w3id.org/example/sub/folders/allowed to http://example.com/flat.html using HTTP status `302 Found`. 

The fifth row is a regular expression, so any hits like https://w3id.org/example/blog/hello-world would redirect to http://example.com/blog/post/hello-world/  - here with a `307 Temporary Redirect`