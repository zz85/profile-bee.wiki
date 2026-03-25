Welcome to the profile-bee wiki!

Here's some interesting links I've found on the web that may be useful for this project


For interactive flamegraph interaction
- http://martinspier.io/d3-flame-graph/

Useful example of inspecting remote processes (used in py-spy iirc)
- https://github.com/benfred/remoteprocess

Other open source continuous profilers (seems to be mostly Go based)
- https://github.com/pyroscope-io/pyroscope
- https://github.com/Granulate/gprofiler (perf based)

Rust profiling
- https://github.com/tikv/pprof-rs

Some blog posts
- https://inspektor.cloud/blog/how-profiler-works/
- https://pyroscope.io/blog/ebpf-profiling-pros-cons/
- https://www.markhansen.co.nz/profiler-uis/ (a collection of different flamegraph UIs, nothing too groundbreaking here - was hoping to find some ascii flamegraphs intead)
- https://blog.px.dev/ebpf-function-tracing/

For rust memory profiling, this is a place to look at
- https://github.com/nnethercote/dhat-rs/blob/master/src/lib.rs (I wonder if it'd be possible to do the same using bpf probes)
- https://eunomia.dev/en/tutorials/16-memleak/#memleak-kernel-space-ebpf-program-implementation
- https://github.com/iovisor/bcc/blob/master/tools/memleak.py
- https://www.reddit.com/r/rust/comments/ojzc3z/implementation_of_an_ebpf_memory_profiler_has/ | https://medium.com/tezedge/halving-the-tezedge-nodes-memory-usage-with-an-ebpf-based-memory-profiler-2bfd32f94f69
- https://www.brendangregg.com/FlameGraphs/memoryflamegraphs.html


Usage of flamegraphs
- https://www.brendangregg.com/Slides/LISA13_Flame_Graphs.pdf (touches CPU, memory, IO, off cpu etc)


Fp (elf, dwarf) vs Orc
https://blogs.oracle.com/linux/post/unwinding-stack-frame-pointers-and-orc
https://github.com/bpftrace/bpftrace/issues/1006

My kitchen sink of ideas
- terminal (curses/tui) based flamegraphs
- interactive [call graph](https://user-images.githubusercontent.com/5244316/68571082-1f50ff80-049d-11ea-8437-211ab0d80480.png)
- streaming flamegraph / timeline flamegraph
- integration with aws codeguru profiler https://github.com/awslabs/aws-sdk-rust/blob/0e6f17c335debcf8908b615399678479e9ff62e8/sdk/codeguruprofiler/README.md?plain=1 https://crates.io/crates/aws-sdk-codeguruprofiler/0.30.0

Other approaches to profiling
- https://developer.mantidproject.org/ProfilingWithValgrind.html
- https://gernotklingler.com/blog/gprof-valgrind-gperftools-evaluation-tools-application-level-cpu-profiling-linux/
- https://www.gabriel.urdhr.fr/2014/05/23/flamegraph/#using-flamegraph-with-the-poor-mans-profiler-based-on-gdb
- https://github.com/markhpc/uwpmp https://github.com/libunwind/libunwind/blob/master/src/elfxx.c#L271-L274
- https://nnethercote.github.io/perf-book/profiling.html
- https://github.com/parca-dev/parca-agent
- https://psy-lob-saw.blogspot.com/2016/02/why-most-sampling-java-profilers-are.html
- https://github.com/async-profiler/async-profiler
- https://github.com/grafana/agent/
- https://github.com/Granulate/gprofiler?tab=readme-ov-file
- https://github.com/open-telemetry/opentelemetry-ebpf-profiler

unwinding / stack walking with no frame pointers
- https://www.polarsignals.com/blog/posts/2022/11/29/profiling-without-frame-pointers | https://www.polarsignals.com/blog/posts/2022/11/29/dwarf-based-stack-walking-using-ebpf
- https://www.elastic.co/blog/universal-profiling-frame-pointers-symbols-ebpf
- https://www.polarsignals.com/blog/posts/2023/10/17/profiling-arm64-with-ebpf-in-parca-agent
- https://www.brendangregg.com/blog/2024-03-17/the-return-of-the-frame-pointers.html
- https://github.com/bpftrace/bpftrace/issues/1744
- https://github.com/bpftrace/bpftrace/issues/1006#issuecomment-770448497
- https://www.brendangregg.com/blog/2016-01-18/ebpf-stack-trace-hack.html
- Instruction pointers: https://github.com/iovisor/bcc/blob/c31a1ca305f787ba53e001ead45ebf65233a32cf/tools/profile.py#L201C35-L201C39
- https://nnethercote.github.io/perf-book/profiling.html
- pprof-rs https://github.com/tikv/pprof-rs/
- async-profiler agent https://crates.io/crates/async-profiler-agent
- https://github.com/rust-lang/backtrace-rs
- https://github.com/dvc94ch/cargo-trace
- https://news.ycombinator.com/item?id=33788794

Continuous profiling services
- [pyroscope](https://pyroscope.io/)
- https://grafana.com/oss/pyroscope/
- https://opentelemetry.io/blog/2024/profiling/
- https://www.elastic.co/observability/universal-profiling
- https://docs.datadoghq.com/getting_started/profiler/ | https://docs.datadoghq.com/profiler/

Profile viewers
- https://www.speedscope.app/
- https://flamegraph.com/
- https://profiler.firefox.com/
- https://ui.perfetto.dev/

Terminal flamegraphs
- https://github.com/YS-L/flamelens
- https://github.com/laixintao/flameshow
- https://github.com/4rtzel/tfg?tab=readme-ov-file

Symbolization
- https://github.com/libbpf/blazesym
- https://github.com/open-telemetry/opentelemetry-ebpf-profiler/pull/267


Recent readings
- https://github.com/dvc94ch/cargo-trace/blob/master/cargo-trace/probe/src/main.rs
- https://deepwiki.com/grafana/opentelemetry-ebpf-profiler/3.2-stack-unwinding
- https://github.com/open-telemetry/opentelemetry-ebpf-profiler/blob/dd0c20701b191975d6c13408c92d7fed637119da/support/ebpf/native_stack_trace.ebpf.c#L860C6-L860C36
- https://github.com/open-telemetry/opentelemetry-ebpf-profiler/blob/3d519eadb550ce96e2919d9b2254ab52663852b1/support/ebpf/tracemgmt.h#L553
- https://github.com/open-telemetry/opentelemetry-ebpf-profiler/blob/main/design-docs/00001-off-cpu-profiling/README.md
- https://github.com/open-telemetry/opentelemetry-ebpf-profiler/blob/main/support/ebpf/off_cpu.ebpf.c
- https://www.phind.com/search/cmbk4ez9o00003b6oup1tjzq4
- https://github.com/iovisor/bcc/pull/4463/files
- https://github.com/parca-dev/parca-agent/releases/tag/v0.10.0 initial ebpf release
  - docs https://github.com/parca-dev/parca-agent/pull/1054/files
  - sharding https://github.com/parca-dev/parca-agent/pull/1042/files
  - table https://github.com/parca-dev/parca-agent/pull/1127/files
- https://lesenechal.fr/en/linux/unwinding-the-stack-the-hard-way
- https://github.com/grafana/opentelemetry-ebpf-profiler/blob/fe88872504be9b779be5e3efbdd4b7ce5d9957ee/nativeunwind/elfunwindinfo/README.md
- https://deepwiki.com/kevin-lesenechal/elf-info/4.5-exception-handling-analysis
- https://deepwiki.com/nbdd0121/unwinding/3.2-unwinding-process
- https://deepwiki.com/grafana/opentelemetry-ebpf-profiler/3.2-stack-unwinding
- https://deepwiki.com/dvc94ch/cargo-trace/3.3-stack-unwinding
- https://deepwiki.com/kevin-lesenechal/elf-info/4.5-exception-handling-analysis
- https://news.ycombinator.com/item?id=33788794

- ebpf tui https://github.com/pythops/oryx
- otel collector https://github.com/elastic/devfiler
- alternative ebpf rust https://github.com/javierhonduco/lightswitch