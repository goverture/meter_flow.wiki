# Benchmark

Everything is in memory so it should be quite performant, but adding resources or scheduling use mutexes.

Use `go-wrk` (https://github.com/tsliwowicz/go-wrk) to benchmark the server.
```
go-wrk -c 50 -d 10 -M POST -H "Content-Type: application/json" -body '{"resource_name": "rate_limited_resource", "num_calls": 5}' http://localhost:8080/schedule
```
I'm getting roughly 150k requests per second locally.