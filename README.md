# Bazel Repository not re-fetched when BUILD.bazel removed

To repro, run

```console
$ bazel build @gtest//:readme  # ok
$ rm -f third_party/gtest/BUILD.bazel
$ bazel build @gtest//:readme  # should fail, but builds ok
```
