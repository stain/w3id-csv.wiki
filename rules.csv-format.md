**Draft**

Any folder can contain a `rules.csv` files. The `.htaccess` in the same folder will be generated/modified, if:

1. There is no `.htaccess` already
2. or the `.htaccess` contains a `## DO NOT EDIT` comment

## rules.csv format

The rules.csv contains a series of URL patterns, using `"` as quote symbol, `,` as separator and `#` as comment. 

The first row MUST be the header row, starting with:

    "src","dest","statuscode"

Any additional columns are ignored and may be used for metadata.

The `src` column contains the path that should be matched, relative to the current directory. The path MUST NOT start with `/` or `./`. The empty string can be used to match the folder root.

Example (`/example/rules.csv`) contains:

```csv
"src","dest","statuscode",
"","http://example.com/home","301"
"me","http://example.com/about-me.html","303"
"sub/folders/allowed","http://example.com/flat.html","302"
"^blog/(.*)/","http://example.com/blog/post/$1/","302"
```

As a table:

src | dest | statuscode |
----| ---- | ---------- |
    | http://example.com/home | 301 |
| me | http://example.com/about-me.html| 303 |
| sub/folders/allowed | http://example.com/flat.html | 302 |
| ^blog/(.*)/ | http://example.com/blog/post/$1/ | 302 |

