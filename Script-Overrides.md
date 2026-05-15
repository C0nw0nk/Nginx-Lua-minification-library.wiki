The ability for script settings to be controlled from nginx configuration file `nginx.conf` or vhosts useful for those who do not want to edit the script but can instead use their vhosts virtual hosts or nginx config files to change settings of the script.

`init_by_lua` / `init_by_lua_block` have maximum size limits / lengths inside `nginx.conf` for large configurations use `init_by_lua_file` and use a .lua file where there are no limits to size.

### Example: nginx.conf inside the http block

```lua
http {

#shared memory addresses in http block
lua_shared_dict html_cache 70m;

#nginx config settings etc
access_by_lua_file minify.lua;
#more config settings and some server stuff

# Override script settings with our own
# for large configurations use
#init_by_lua_file custom_settings.lua #you can make your configurations as big as you like without hitting limits
init_by_lua '

if localized_global == nil then --if global not exists
localized_global = {} --define global var that script can read
end
localized_global.content_cache = {
	{
		".*", --regex match any site / path
		"", --empty string matches all "" content-type valid types are text/html or text to match all text formats or text/css text/javascript etc
		--lua_shared_dict html_cache 10m; #HTML pages cache
		ngx.shared.html_cache, --shared cache zone to use or empty string to not use "" lua_shared_dict html_cache 10m; #HTML pages cache
		60, --ttl for cache or ""
		1, --enable logging 1 to enable 0 to disable
		{200,206,}, --response status codes to cache
		{"GET",}, --request method to cache
		{ --bypass cache on cookie use nil or empty string "" to not bypass on cookies
			--{
			--	".*", --cookie name regex ".*" for any cookie
			--	".*", --cookie value ".*" for any value
			--	0, --0 guest user cache only 1 both guest and logged in user cache useful if logged_in cookie is present then cache key will include cookies
			--},
			{"logged_in","1",0,},
		}, --bypass cache on cookie
		{"/login.html","/administrator","/admin*.$",}, --bypass cache urls use nil or empty string "" to not bypass on urls
		1, --Send cache status header X-Cache-Status: HIT, X-Cache-Status: MISS
		2, --0 do not remove set-cookie header 1 remove set-cookie header on both HIT/UPDATING 2 remove from HIT ONLY 3 remove from UPDATING ONLY if serving from cache or updating cache page remove cookie headers (for dynamic sites you should do this to stay as guest only cookie headers will be sent on bypass pages)
		ngx.var.request_uri, --url to use you can do "/index.html", as an example localized.request_uri is best.
		false, --true to use lua resty.http library if exist if you set this to true you can change localized.request_uri above to "https://www.google.com/", as an example.
		{ --Content Modifier Modification/Minification / Minify HTML output
			--Usage :
			--Regex, Replacement
			--Text, Replacement
			--You can use this to alter contents of the page output.
			--Example :
			--{"replace me", " with me! ",},
			--{"</head>", "<script type='text/javascript' src='../jquery.min.js'></script></head>",} --inject javascript into html page
			--{"<!--[^>]-->", "",}, --remove nulled out html example !! I DO NOT RECOMMEND REMOVING COMMENTS, THIS COULD BREAK YOUR ENTIRE WEBSITE FOR OLD BROWSERS, BE AWARE
			--{"(//[^.*]*.\n)", "",}, -- Example: this //will remove //comments (result: this remove)
			--{"(/%*[^*]*%*/)", "",}, -- Example: this /*will*/ remove /*comments*/ (result: this remove)
			--{"<style>(.*)%/%*(.*)%*%/(.*)</style>", "<style>%1%3</style>",},
			--{"<script>(.*)%/%*(.*)%*%/(.*)</script>", "<script>%1%3</script>",},
			--{"[ \t]+$", "",}, --remove break lines (execution order of regex matters keep this last)
			--{"<!%-%-[^%[]-->", "",},
			--{"%s%s+", " ",},
			--{"\n\n*", " ",},
			--{"\n*$", ""},
		},
		"", --1e+6, --Maximum content size to cache in bytes 1e+6 = 1MB content larger than this wont be cached empty string "" to skip
		"", --Minimum content size to cache in bytes content smaller than this wont be cached empty string "" to skip
		{"content-type","content-range","content-length","etag","last-modified","set-cookie",}, --headers you can use this to specify what headers you want to keep on your cache HIT/UPDATING output
		--Request header forwarding / overrides :
		--the way ngx.location.capture works with request headers is it forwards your browser request headers to the ngx.location you can remove them using a table by setting the request header from your browser to nil
		--you can over ride your browsers request headers being sent to the backend using a table any headers your browser sends that is not specified in the table will not be overridden and will still go to the ngx location as is.
		--nil,--nil or empty table to use browsers request headers
		{ --override browsers request headers
			--["Content-Type"] = "application/x-www-form-urlencoded", --add this header to request being sent to backend
			--["Accept"] = localized.ngx_req_get_headers()["Accept"], --override this header being sent with the contents of browsers accept value
			--["host"] = "www.google.com", --override this header to request being sent to backend
			--["priority"] = "", --remove this header from the request being sent to the backened
		},
	}
}

';

}
```


I want each website or server address to use its own settings ? Heres how.

```lua
http {

#shared memory addresses in http block
lua_shared_dict html_cache 70m;

#nginx config settings etc
access_by_lua_file minify.lua;
#more config settings and some server stuff

server {
listen 80; #ipv4
listen [::]:80; #ipv6
server_name  localhost;

# Override script settings with our own
# for large configurations use
#set_by_lua_file $localized_global custom_settings.lua #you can make your configurations as big as you like without hitting limits
set_by_lua $localized_global '

local load = load
local localized_global = [[
if localized_global == nil then --if global not exists
localized_global = {} --define global var that script can read
end
localized_global.content_cache = {
	{
		".*", --regex match any site / path
		"", --empty string matches all "" content-type valid types are text/html or text to match all text formats or text/css text/javascript etc
		--lua_shared_dict html_cache 10m; #HTML pages cache
		ngx.shared.html_cache, --shared cache zone to use or empty string to not use "" lua_shared_dict html_cache 10m; #HTML pages cache
		60, --ttl for cache or ""
		1, --enable logging 1 to enable 0 to disable
		{200,206,}, --response status codes to cache
		{"GET",}, --request method to cache
		{ --bypass cache on cookie use nil or empty string "" to not bypass on cookies
			--{
			--	".*", --cookie name regex ".*" for any cookie
			--	".*", --cookie value ".*" for any value
			--	0, --0 guest user cache only 1 both guest and logged in user cache useful if logged_in cookie is present then cache key will include cookies
			--},
			{"logged_in","1",0,},
		}, --bypass cache on cookie
		{"/login.html","/administrator","/admin*.$",}, --bypass cache urls use nil or empty string "" to not bypass on urls
		1, --Send cache status header X-Cache-Status: HIT, X-Cache-Status: MISS
		2, --0 do not remove set-cookie header 1 remove set-cookie header on both HIT/UPDATING 2 remove from HIT ONLY 3 remove from UPDATING ONLY if serving from cache or updating cache page remove cookie headers (for dynamic sites you should do this to stay as guest only cookie headers will be sent on bypass pages)
		ngx.var.request_uri, --url to use you can do "/index.html", as an example localized.request_uri is best.
		false, --true to use lua resty.http library if exist if you set this to true you can change localized.request_uri above to "https://www.google.com/", as an example.
		{ --Content Modifier Modification/Minification / Minify HTML output
			--Usage :
			--Regex, Replacement
			--Text, Replacement
			--You can use this to alter contents of the page output.
			--Example :
			--{"replace me", " with me! ",},
			--{"</head>", "<script type='text/javascript' src='../jquery.min.js'></script></head>",} --inject javascript into html page
			--{"<!--[^>]-->", "",}, --remove nulled out html example !! I DO NOT RECOMMEND REMOVING COMMENTS, THIS COULD BREAK YOUR ENTIRE WEBSITE FOR OLD BROWSERS, BE AWARE
			--{"(//[^.*]*.\n)", "",}, -- Example: this //will remove //comments (result: this remove)
			--{"(/%*[^*]*%*/)", "",}, -- Example: this /*will*/ remove /*comments*/ (result: this remove)
			--{"<style>(.*)%/%*(.*)%*%/(.*)</style>", "<style>%1%3</style>",},
			--{"<script>(.*)%/%*(.*)%*%/(.*)</script>", "<script>%1%3</script>",},
			--{"[ \t]+$", "",}, --remove break lines (execution order of regex matters keep this last)
			--{"<!%-%-[^%[]-->", "",},
			--{"%s%s+", " ",},
			--{"\n\n*", " ",},
			--{"\n*$", ""},
		},
		"", --1e+6, --Maximum content size to cache in bytes 1e+6 = 1MB content larger than this wont be cached empty string "" to skip
		"", --Minimum content size to cache in bytes content smaller than this wont be cached empty string "" to skip
		{"content-type","content-range","content-length","etag","last-modified","set-cookie",}, --headers you can use this to specify what headers you want to keep on your cache HIT/UPDATING output
		--Request header forwarding / overrides :
		--the way ngx.location.capture works with request headers is it forwards your browser request headers to the ngx.location you can remove them using a table by setting the request header from your browser to nil
		--you can over ride your browsers request headers being sent to the backend using a table any headers your browser sends that is not specified in the table will not be overridden and will still go to the ngx location as is.
		--nil,--nil or empty table to use browsers request headers
		{ --override browsers request headers
			--["Content-Type"] = "application/x-www-form-urlencoded", --add this header to request being sent to backend
			--["Accept"] = localized.ngx_req_get_headers()["Accept"], --override this header being sent with the contents of browsers accept value
			--["host"] = "www.google.com", --override this header to request being sent to backend
			--["priority"] = "", --remove this header from the request being sent to the backened
		},
	},
}

]]
return load(localized_global,"=localized_global_settings")() --loadstring to run lua code from our set ngx variable

';

location / {
root   html;
index  index.html index.htm;
}

} #end server block

} #end http block
```

As you can see rather than using `init_by_lua` what would be in the `http {` block we use `set_by_lua $localized_global` what can be used inside the `server {` block and as you can see from this page the execution order of phases in nginx lua `set_by_` executes before the `access` phase.

[Wiki page on Execution ordering](https://github.com/C0nw0nk/Nginx-Lua-Anti-DDoS/wiki/Execution-Order)
