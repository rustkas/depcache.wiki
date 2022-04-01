## How to start depcache server

`{ok, Server} = depcache:start_link([]).`

## How to stop depcache server

`ok =  gen_server:stop(Server).`