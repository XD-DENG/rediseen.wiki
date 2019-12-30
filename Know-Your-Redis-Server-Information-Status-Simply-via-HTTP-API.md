Redis CLI provides a nice [command "INFO"](https://redis.io/commands/info) to allow users to understand the information and statistics about the server. The information it provides include
- general information about the Redis server
- client connections
- memory consumption
- CPU consumption
- etc.

Now with [`Rediseen`](https://github.com/XD-DENG/rediseen) (as from version 2.1.0), you can expose & read these information much more conveniently, simply via HTTP API.

### Install & Start the Service
```bash
brew install XD-DENG/rediseen/rediseen

export REDISEEN_REDIS_URI="redis://:@localhost:6379"
rediseen start
```

### Get the Redis Server Information/Statistics

Now you're ready to go!

```bash
GET /info
```

You can also specify which exact section you want, so the network I/O will be much smaller. For example, if you are only interested in CPU consumption, you can specify "cpu" in the URL.

```bash
GET /info/cpu
```

### Authentication

Rediseen also supports API Key authentication. Simply run the line below before your start `Rediseen` service.

```bash
export REDISEEN_API_KEY="demo_key"
```

Once it's set, client will have to add the API key as X-API-KEY in their HTTP header in order to access the service, otherwise 401 error (Unauthorized) will be returned.

```bash
# REJECTED: No X-API-KEY is given in HTTP header
curl -s http://localhost:8000/info
{
  "error": "unauthorized"
}

# REJECTED: Wrong X-API-KEY is given in HTTP header
curl -s -H "X-API-KEY: wrong_key" http://localhost:8000/info
{
  "error": "unauthorized"
}

# ACCEPTED: Correct X-API-KEY is given in HTTP header
curl -s -H "X-API-KEY: demo_key" http://localhost:8000/info/server

```
