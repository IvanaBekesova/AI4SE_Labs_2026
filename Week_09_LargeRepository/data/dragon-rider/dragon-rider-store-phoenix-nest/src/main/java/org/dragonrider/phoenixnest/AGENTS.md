# phoenixnest

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `package-info.java`
- `PhoenixNestConnection.java: PhoenixNestConnection`
- `PhoenixNestContants.java: PhoenixNestContants`
- Direct public/protected methods include: getPhoenixNestHost, getRedisport, getPhoenixNestPassword, getJedis, destroyPool, getPhoenixNestPoolMaxTotal, setPhoenixNestPoolMaxTotal, getPhoenixNestPoolTimeout, setPhoenixNestPoolTimeout, getJedisPool.

## Connections
- This folder belongs under `dragon-rider-store-phoenix-nest/src/main/java/org/dragonrider`.
- External imports visible in direct Java files include `redis.clients.jedis`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
