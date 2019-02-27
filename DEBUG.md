# DEBUG logging

see [debug documentation](https://www.npmjs.com/package/debug)

## options

#### options

console DEBUG=opcuaCompact:{option},opcuaCompact:{option},...
 
 * server
    * server:details 
    * server:sandbox
    * server:error
 
#### verbose examples

    DEBUG=opcuaCompact:server*,opcuaCompact:sandbox* node-red -v

    DEBUG=opcuaCompact* node-red -v

#### moderate examples

    DEBUG=opcuaCompact:server node-red

    DEBUG=opcuaCompact:sandbox node-red

You could also use other environment variables.