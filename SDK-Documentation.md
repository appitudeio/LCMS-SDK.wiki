# Table of Contents
1. [Redirect](#Redirect)
2. [Request](#Request)
3. [Response](#Response)
4. [Route](#Route)
5. [Node](#Node)
***

# Redirect
Redirects to given Url, Route or something else.

## Methods
    ::to(string url = null): Self

    ::route(alias, arguments = null): Self

    ::back(): Self

    ::dispatch(): Exit (Header)

### Helpers
    ::with(key, value): Self 
    // Session flash, data flushed after page load

    ::code(int code): Self
    // E.g 301, 404



***

# Request
Available inside Controllers ($this->request)

### Bags
+ ->query      = InputBag
+ ->session    = SessionBag
+ ->attributes = ParameterBag
+ ->cookies    = CookieBag
+ ->files      = FileBag
+ ->server     = ServerBag
+ ->headers    = HeaderBag
+ ->request    = InputBag

ParameterBag 
`get, set, has, remove`

InputBag [ParameterBag]
`all`

SessionBag [ParameterBag]
`get, set, has, forget, flash`

CookieBag [ParameterBag]
`
defaults: [expires: "", path: "/", domain: "", secure: true, samesite: Lax]
`

FileBag [ParameterBag]

ServerBag [ParameterBag]
`getHeaders`

HeaderBag [ParameterBag]
`add, contains, count, all`

## File upload
`$file = new \LCMS\Core\File(request->files->get("filename"));`

`isValid, getError, getErrorMessage, getName, move(dir, new_filename), getMaxFilesize`


## Methods
    setAuth(auth_object)
    getAuthObject() // Returs above authObj

    setLanguage(language) // https://www.sitepoint.com/iso-2-letter-language-codes/
    // Appends the language onto REQUEST_URI automatically

    root() // https://domain.com
    url() // /subpage
    fullUrl() // https://domain.com/subpage
    path() // /subpage?query
    isSecure() // Returns true if https
    ip() // Returns user IP (CF-fix)

***

# Response
+ Returns e.g array for ajax response (Array -> json)
+ `dispatch: Json-encoded + exit`

***

# Route
Structures whole website

## Structure
+ ::add(url_pattern, [ caller ]): Self
+ ::get(url_pattern, [ caller ]): Self
+ ::post(url_pattern, [ caller ]): Self
+ ::ajax(url_pattern, [ caller ]): Self
+ ::any(methods, url_pattern, [ caller ]): Self

## Structure helpers
+ alias(String alias): Self
+ group(fn): Self
+ require([inputs]) // E.g POST or GET-variables

## Methods
+ setNamespace(namespace): String // Prepends e.g subfolder
+ url(alias, arguments: null, absolute: true): String
+ getRouteFromUrl(url)

***

# Node
