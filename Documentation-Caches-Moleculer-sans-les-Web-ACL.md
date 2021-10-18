# Documentation Caches Moleculer sans les Web ACL

## CODE

If you don't have @semapps/webacl package install in your middleware package.json
install it in middleware directory with :
```
    npm install @semapps/webacl --save
```
Change your molecular.config.js file : 

```
const { CacherMiddleware } = require('@semapps/webacl');

// Use the cacher only if Redis is configured
const cacherConfig =  {
  type: 'Redis',
  options: {
    prefix: 'action',
    ttl: 2592000, // Keep in cache for one month
    redis: process.env.SEMAPPS_REDIS_URL
  }
};

module.exports = {
  // You can set all ServiceBroker configurations here
  // See https://moleculer.services/docs/0.14/configuration.html
  middlewares: [
    CacherMiddleware(cacherConfig),
  ]
};
```
Add "SEMAPPS_REDIS_URL=redis://redis:6379/0" to middleware environnement variable in docker-compose file or .env file.

# Manage Redis
```
    docker exec -it redis_passerelle redis-cli
```

## See Data
To see data in redis docker use "KEYS *" command
```
    127.0.0.1:6379> KEYS *
```
## Reset cache
You can use FLUSHALL command to clear redis data
```
    127.0.0.1:6379> FLUSHALL
```