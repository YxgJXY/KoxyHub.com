local send=request or http_request
assert(type(send)=='function','HTTP requests are unavailable in this runtime')
local r=send({Url='https://regression-rich-transparent-florists.trycloudflare.com/loader.lua',Method='GET',Headers={['X-KoxyHub-Client']='loader-v2'}})
assert(r and r.StatusCode==200 and type(r.Body)=='string','Key-system server is unavailable')
assert(loadstring(r.Body,'KoxyHubKeySystem'))()
