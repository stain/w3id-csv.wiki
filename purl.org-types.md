https://github.com/stain/persistenturls/blob/1.6/src/mod-purl-admin/modules/mod-purl-admin/org/purl/accessor/purl/PURLResolverAccessor.java#L36

```java

        commandMap.put("301", redirectResolver);
        commandMap.put("302", redirectResolver);
        commandMap.put("303", seeAlsoResolver);
        commandMap.put("307", redirectResolver);
        commandMap.put("404", goneResolver);
        commandMap.put("410", goneResolver);
        commandMap.put("partial", partialRedirectResolver);
        commandMap.put("partial-append-extension", partialAppendExtensionRedirectResolveCommand);
        commandMap.put("partial-ignore-extension", partialIgnoreExtensionRedirectResolver);
        commandMap.put("partial-replace-extension", partialReplaceExtensionRedirectResolver);
        commandMap.put("validate", purlValidator);
        commandMap.put("chain", chainResolver);
```

`3xx` codes are different http redirect status codes.

`4xx` codes don't redirect, but give an error page, like `404 Not Found` or `410 Gone`.. not sure how we will support those - use HTTPd's Alias mechanism? 

The `partial` ones are basically wild-card matching, with some optional file extension handling. I think they all return by 302 status code.

`validate` and `chain`..  not sure
