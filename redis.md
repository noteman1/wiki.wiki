# install redis on mac os

```sh
$ brew install redis
```

# show info redis

```sh
$ bres services info redis
```

# start redis

```sh
$ brew services start redis
```

# stop redis

```sh
$ brew services stop redis
```

# connect to redis
```sh
$ redis-cli
```

# check redis
```sh
> ping
PONG
```

# main command
## save & read data
```sh
> set mykey:key1 value1
OK
> get mykey:key1
"value1"
> set mykey:key2 "my value"
OK
> get mykey:key2
"my value"
```

## get all keys
```sh
> keys *
1) "mykey:key1"
2) "mykey:key2"
```

## delete data
```sh
> del mykey:key1
(integer) 1
```

## delete all data
```sh
> flushall
OK
```

## save data with TTL (expire time, seconds)
```sh
> set key1 value1 ex 30
OK
```

## check remain TTL
```sh
> ttl key1
(integer) 15
```
if TTL is expired  
(integer) -2  
if key exists but TTL is not set  
(integer) -1  










