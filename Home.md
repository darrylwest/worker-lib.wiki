# Worker Library Wiki

## Design Goals

* a domain specific set of workers/supervisors for long running, multi-step tasks
* ability to easily create and use for db, cache, k/v, etc
* simple to understand and use
* similar to erlang/elixir supervised GenServer

## Non-Goals

* not for small jobs like simple math or single-step jobs
* intended for large jobs so maximize for simplicity over speed
* don't replicate what simple async does with simple tasks

## Cache Worker
