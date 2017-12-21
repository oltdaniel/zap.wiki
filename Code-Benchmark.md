Targeting the best performance we need some benchmarks that shows whats the best way to do something: Here are the results:

```
     Running target/release/deps/convert-7013a8386e0cf0fe

running 3 tests
test tests::bench_limited_usize_to_ascii ... bench:           7 ns/iter (+/- 0)
test tests::bench_usize_to_ascii         ... bench:          49 ns/iter (+/- 1)
test tests::bench_usize_to_string        ... bench:          54 ns/iter (+/- 1)

test result: ok. 0 passed; 0 failed; 0 ignored; 3 measured; 0 filtered out

     Running target/release/deps/parse_request-5054ddc481af6c51

running 1 test
test tests::bench_parse_request ... bench:          29 ns/iter (+/- 1)

test result: ok. 0 passed; 0 failed; 0 ignored; 1 measured; 0 filtered out

     Running target/release/deps/push_bytes-20bf5629bafb35cb

running 6 tests
test tests::bench_all_combined        ... bench:          27 ns/iter (+/- 2)
test tests::bench_extend_from_slice   ... bench:           9 ns/iter (+/- 1)
test tests::bench_fastwrite           ... bench:          14 ns/iter (+/- 0)
test tests::bench_push_bstr_to_buffer ... bench:           8 ns/iter (+/- 1)
test tests::bench_push_to_buffer      ... bench:           8 ns/iter (+/- 1)
test tests::bench_string_to_push      ... bench:           7 ns/iter (+/- 0)

test result: ok. 0 passed; 0 failed; 0 ignored; 6 measured; 0 filtered out

     Running target/release/deps/push_headers-bf484fcf3cb4f28c

running 2 tests
test tests::bench_bytes_to_bytes_out ... bench:          65 ns/iter (+/- 3)
test tests::bench_vec_to_bytes_out   ... bench:         162 ns/iter (+/- 3)

test result: ok. 0 passed; 0 failed; 0 ignored; 2 measured; 0 filtered out
```