This post is an appendix for [PostgREST API Guide/stored-procedures](http://postgrest.org/en/v5.2/api.html#stored-procedures). Step-by-step:

## 1. Install SQL examples
Run at `psql` or similar:
```sql
CREATE FUNCTION add_them(a integer, b integer)
RETURNS integer AS $$
 SELECT a + b;
$$ LANGUAGE SQL IMMUTABLE STRICT;
```
## 2. Cache refresh

Run at server (by `ssh` or similar)

*  for dockered PostgREST
   *  Use `docker kill --signal=HUP <container id or name>` to reload. Or just restart the container. 
* for commom PostgREST, [schema reloading](http://postgrest.org/en/v5.2/admin.html#schema-reloading): `killall -SIGUSR1 postgrest`

## 3. Test with curl

1. `curl "http://localhost:3000/rpc/add_them?a=1&b=2"` returns `3`.
2. `curl -H "Content-Type: application/json" --request POST --data '{"a": 1, "b": 2}' http://localhost:3000/rpc/add_them` returns `3`.
3.  ... variant functions non-IMMUTABLE or non-STRICT
