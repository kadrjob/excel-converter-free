# Сторонние компоненты

«Платформа конвертации» использует сторонние библиотеки. Ниже — состав компонентов и идентификаторы лицензий, полученные из `Cargo.lock` и графа Go-модулей на дату сборки.
Тексты лицензий находятся в исходных пакетах; ссылки на исходники — в таблице.

- Rust-компонентов: **539**
- Go-компонентов: **174**
- Компонентов с GPL/AGPL/LGPL в метаданных: **0**

## Rust-компоненты

| Компонент | Версия | Лицензия | Источник |
|---|---:|---|---|
| `addr2line` | `0.25.1` | `см. исходный пакет` | см. `Cargo.lock` |
| `adler2` | `2.0.1` | `0BSD OR MIT OR Apache-2.0` | https://github.com/oyvindln/adler2 |
| `aes` | `0.8.4` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/block-ciphers |
| `ahash` | `0.8.12` | `MIT OR Apache-2.0` | https://github.com/tkaitchuck/ahash |
| `aho-corasick` | `1.1.5` | `Unlicense OR MIT` | https://github.com/BurntSushi/aho-corasick |
| `alloc-no-stdlib` | `2.0.4` | `BSD-3-Clause` | https://github.com/dropbox/rust-alloc-no-stdlib |
| `alloc-stdlib` | `0.2.4` | `BSD-3-Clause` | https://github.com/dropbox/rust-alloc-no-stdlib |
| `allocator-api2` | `0.2.21` | `MIT OR Apache-2.0` | https://github.com/zakarumych/allocator-api2 |
| `amq-protocol` | `7.2.3` | `BSD-2-Clause` | https://github.com/amqp-rs/amq-protocol |
| `amq-protocol-tcp` | `7.2.3` | `BSD-2-Clause` | https://github.com/amqp-rs/amq-protocol |
| `amq-protocol-types` | `7.2.3` | `BSD-2-Clause` | https://github.com/amqp-rs/amq-protocol |
| `amq-protocol-uri` | `7.2.3` | `BSD-2-Clause` | https://github.com/amqp-rs/amq-protocol |
| `android-tzdata` | `0.1.1` | `см. исходный пакет` | см. `Cargo.lock` |
| `android_system_properties` | `0.1.5` | `см. исходный пакет` | см. `Cargo.lock` |
| `anstream` | `1.0.0` | `MIT OR Apache-2.0` | https://github.com/rust-cli/anstyle.git |
| `anstyle` | `1.0.14` | `MIT OR Apache-2.0` | https://github.com/rust-cli/anstyle.git |
| `anstyle-parse` | `1.0.0` | `MIT OR Apache-2.0` | https://github.com/rust-cli/anstyle.git |
| `anstyle-query` | `1.1.5` | `MIT OR Apache-2.0` | https://github.com/rust-cli/anstyle.git |
| `anstyle-wincon` | `3.0.11` | `MIT OR Apache-2.0` | https://github.com/rust-cli/anstyle.git |
| `anyhow` | `1.0.104` | `MIT OR Apache-2.0` | https://github.com/dtolnay/anyhow |
| `ar_archive_writer` | `0.5.3` | `Apache-2.0 WITH LLVM-exception` | https://github.com/rust-lang/ar_archive_writer |
| `arc-swap` | `1.9.2` | `MIT OR Apache-2.0` | https://github.com/vorner/arc-swap |
| `arcstr` | `1.2.0` | `Apache-2.0 OR MIT OR Zlib` | https://github.com/thomcc/arcstr |
| `argminmax` | `0.6.3` | `MIT` | https://github.com/jvdd/argminmax |
| `array-init-cursor` | `0.2.1` | `MIT/Apache-2.0` | https://github.com/planus-org/planus |
| `arrayref` | `0.3.9` | `BSD-2-Clause` | https://github.com/droundy/arrayref |
| `arrayvec` | `0.7.8` | `MIT OR Apache-2.0` | https://github.com/bluss/arrayvec |
| `ascii` | `1.1.0` | `Apache-2.0 OR MIT` | https://github.com/tomprogrammer/rust-ascii |
| `asn1-rs` | `0.7.2` | `MIT OR Apache-2.0` | https://github.com/rusticata/asn1-rs.git |
| `asn1-rs-derive` | `0.6.0` | `MIT OR Apache-2.0` | https://github.com/rusticata/asn1-rs.git |
| `asn1-rs-impl` | `0.2.0` | `MIT/Apache-2.0` | https://github.com/rusticata/asn1-rs.git |
| `async-channel` | `2.5.0` | `Apache-2.0 OR MIT` | https://github.com/smol-rs/async-channel |
| `async-executor` | `1.14.0` | `Apache-2.0 OR MIT` | https://github.com/smol-rs/async-executor |
| `async-global-executor` | `3.1.0` | `Apache-2.0 OR MIT` | https://github.com/Keruspe/async-global-executor |
| `async-global-executor-trait` | `2.2.0` | `Apache-2.0 OR MIT` | https://github.com/amqp-rs/executor-trait |
| `async-io` | `1.13.0` | `Apache-2.0 OR MIT` | https://github.com/smol-rs/async-io |
| `async-io` | `2.6.0` | `Apache-2.0 OR MIT` | https://github.com/smol-rs/async-io |
| `async-lock` | `2.8.0` | `Apache-2.0 OR MIT` | https://github.com/smol-rs/async-lock |
| `async-lock` | `3.4.2` | `Apache-2.0 OR MIT` | https://github.com/smol-rs/async-lock |
| `async-reactor-trait` | `1.1.0` | `Apache-2.0 OR MIT` | https://github.com/amqp-rs/reactor-trait |
| `async-stream` | `0.3.6` | `MIT` | https://github.com/tokio-rs/async-stream |
| `async-stream-impl` | `0.3.6` | `MIT` | https://github.com/tokio-rs/async-stream |
| `async-task` | `4.7.1` | `Apache-2.0 OR MIT` | https://github.com/smol-rs/async-task |
| `async-trait` | `0.1.91` | `MIT OR Apache-2.0` | https://github.com/dtolnay/async-trait |
| `atoi_simd` | `0.17.0` | `MIT OR Apache-2.0` | https://github.com/RoDmitry/atoi_simd |
| `atoi_simd` | `0.18.1` | `MIT OR Apache-2.0` | https://github.com/RoDmitry/atoi_simd |
| `atomic-waker` | `1.1.2` | `Apache-2.0 OR MIT` | https://github.com/smol-rs/atomic-waker |
| `autocfg` | `1.5.1` | `Apache-2.0 OR MIT` | https://github.com/cuviper/autocfg |
| `backon` | `1.6.0` | `Apache-2.0` | https://github.com/Xuanwo/backon |
| `backtrace` | `0.3.76` | `см. исходный пакет` | см. `Cargo.lock` |
| `base64` | `0.22.1` | `MIT OR Apache-2.0` | https://github.com/marshallpierce/rust-base64 |
| `base64ct` | `1.8.3` | `Apache-2.0 OR MIT` | https://github.com/RustCrypto/formats |
| `bincode` | `2.0.1` | `MIT` | https://github.com/bincode-org/bincode |
| `bincode_derive` | `2.0.1` | `MIT` | https://github.com/bincode-org/bincode |
| `bitflags` | `1.3.2` | `MIT/Apache-2.0` | https://github.com/bitflags/bitflags |
| `bitflags` | `2.13.1` | `MIT OR Apache-2.0` | https://github.com/bitflags/bitflags |
| `blake3` | `1.8.5` | `CC0-1.0 OR Apache-2.0 OR Apache-2.0 WITH LLVM-exception` | https://github.com/BLAKE3-team/BLAKE3 |
| `block-buffer` | `0.10.4` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/utils |
| `block-padding` | `0.3.3` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/utils |
| `blocking` | `1.7.0` | `Apache-2.0 OR MIT` | https://github.com/smol-rs/blocking |
| `boxcar` | `0.2.14` | `MIT` | https://github.com/ibraheemdev/boxcar |
| `brotli` | `8.0.4` | `BSD-3-Clause AND MIT` | https://github.com/dropbox/rust-brotli |
| `brotli-decompressor` | `5.0.3` | `BSD-3-Clause/MIT` | https://github.com/dropbox/rust-brotli-decompressor |
| `bumpalo` | `3.20.3` | `MIT OR Apache-2.0` | https://github.com/fitzgen/bumpalo |
| `bytemuck` | `1.25.2` | `Zlib OR Apache-2.0 OR MIT` | https://github.com/Lokathor/bytemuck |
| `bytemuck_derive` | `1.11.0` | `Zlib OR Apache-2.0 OR MIT` | https://github.com/Lokathor/bytemuck |
| `byteorder` | `1.5.0` | `Unlicense OR MIT` | https://github.com/BurntSushi/byteorder |
| `bytes` | `1.12.1` | `MIT` | https://github.com/tokio-rs/bytes |
| `calamine` | `0.39.0` | `MIT` | https://github.com/tafia/calamine |
| `castaway` | `0.2.4` | `MIT` | https://github.com/sagebind/castaway |
| `cbc` | `0.1.2` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/block-modes |
| `cc` | `1.4.0` | `MIT OR Apache-2.0` | https://github.com/rust-lang/cc-rs |
| `cfb` | `0.16.0` | `MIT` | https://github.com/mdsteele/rust-cfb |
| `cfg-if` | `1.0.4` | `MIT OR Apache-2.0` | https://github.com/rust-lang/cfg-if |
| `cfg_aliases` | `0.2.2` | `MIT` | https://github.com/katharostech/cfg_aliases |
| `chacha20` | `0.10.1` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/stream-ciphers |
| `chrono` | `0.4.41` | `MIT OR Apache-2.0` | https://github.com/chronotope/chrono |
| `chrono-tz` | `0.10.4` | `MIT OR Apache-2.0` | https://github.com/chronotope/chrono-tz |
| `chunked_transfer` | `1.5.0` | `MIT OR Apache-2.0` | https://github.com/frewsxcv/rust-chunked-transfer |
| `cipher` | `0.4.4` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/traits |
| `clap` | `4.6.5` | `MIT OR Apache-2.0` | https://github.com/clap-rs/clap |
| `clap_builder` | `4.6.5` | `MIT OR Apache-2.0` | https://github.com/clap-rs/clap |
| `clap_derive` | `4.6.4` | `MIT OR Apache-2.0` | https://github.com/clap-rs/clap |
| `clap_lex` | `1.1.0` | `MIT OR Apache-2.0` | https://github.com/clap-rs/clap |
| `cms` | `0.2.3` | `Apache-2.0 OR MIT` | https://github.com/RustCrypto/formats/tree/master/cms |
| `codepage` | `0.1.2` | `Apache-2.0 OR MIT` | https://github.com/hsivonen/codepage |
| `colorchoice` | `1.0.5` | `MIT OR Apache-2.0` | https://github.com/rust-cli/anstyle.git |
| `combine` | `4.6.7` | `MIT` | https://github.com/Marwes/combine |
| `compact_str` | `0.9.1` | `MIT` | https://github.com/ParkMyCar/compact_str |
| `concurrent-queue` | `2.5.0` | `Apache-2.0 OR MIT` | https://github.com/smol-rs/concurrent-queue |
| `const-oid` | `0.9.6` | `Apache-2.0 OR MIT` | https://github.com/RustCrypto/formats/tree/master/const-oid |
| `constant_time_eq` | `0.4.2` | `CC0-1.0 OR MIT-0 OR Apache-2.0` | https://github.com/cesarb/constant_time_eq |
| `constant_time_eq` | `0.6.1` | `CC0-1.0 OR MIT-0 OR Apache-2.0` | https://codeberg.org/cesarb/constant_time_eq |
| `convplat_core` | `1.0.6` | `см. исходный пакет` | см. `Cargo.lock` |
| `cookie-factory` | `0.3.3` | `MIT` | https://github.com/rust-bakery/cookie-factory |
| `core-foundation` | `0.10.1` | `см. исходный пакет` | см. `Cargo.lock` |
| `core-foundation` | `0.9.4` | `см. исходный пакет` | см. `Cargo.lock` |
| `core-foundation-sys` | `0.8.7` | `см. исходный пакет` | см. `Cargo.lock` |
| `cpufeatures` | `0.2.17` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/utils |
| `cpufeatures` | `0.3.0` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/utils |
| `crc32fast` | `1.5.0` | `MIT OR Apache-2.0` | https://github.com/srijs/rust-crc32fast |
| `crossbeam` | `0.8.4` | `MIT OR Apache-2.0` | https://github.com/crossbeam-rs/crossbeam |
| `crossbeam-channel` | `0.5.16` | `MIT OR Apache-2.0` | https://github.com/crossbeam-rs/crossbeam |
| `crossbeam-deque` | `0.8.7` | `MIT OR Apache-2.0` | https://github.com/crossbeam-rs/crossbeam |
| `crossbeam-epoch` | `0.9.20` | `MIT OR Apache-2.0` | https://github.com/crossbeam-rs/crossbeam |
| `crossbeam-queue` | `0.3.13` | `MIT OR Apache-2.0` | https://github.com/crossbeam-rs/crossbeam |
| `crossbeam-utils` | `0.8.22` | `MIT OR Apache-2.0` | https://github.com/crossbeam-rs/crossbeam |
| `crunchy` | `0.2.4` | `см. исходный пакет` | см. `Cargo.lock` |
| `crypto-common` | `0.1.7` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/traits |
| `csv` | `1.4.0` | `Unlicense/MIT` | https://github.com/BurntSushi/rust-csv |
| `csv-core` | `0.1.13` | `Unlicense/MIT` | https://github.com/BurntSushi/rust-csv |
| `curve25519-dalek` | `4.1.3` | `BSD-3-Clause` | https://github.com/dalek-cryptography/curve25519-dalek/tree/main/curve25519-dalek |
| `curve25519-dalek-derive` | `0.1.1` | `MIT/Apache-2.0` | https://github.com/dalek-cryptography/curve25519-dalek |
| `data-encoding` | `2.11.1` | `MIT` | https://github.com/ia0/data-encoding |
| `debug_unsafe` | `0.1.4` | `MIT OR Apache-2.0` | https://github.com/RoDmitry/debug_unsafe |
| `der` | `0.7.10` | `Apache-2.0 OR MIT` | https://github.com/RustCrypto/formats/tree/master/der |
| `der-parser` | `10.0.0` | `MIT OR Apache-2.0` | https://github.com/rusticata/der-parser.git |
| `der_derive` | `0.7.3` | `Apache-2.0 OR MIT` | https://github.com/RustCrypto/formats/tree/master/der/derive |
| `deranged` | `0.5.8` | `MIT OR Apache-2.0` | https://github.com/jhpratt/deranged |
| `des` | `0.8.1` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/block-ciphers |
| `dhat` | `0.3.3` | `см. исходный пакет` | см. `Cargo.lock` |
| `digest` | `0.10.7` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/traits |
| `displaydoc` | `0.2.7` | `MIT OR Apache-2.0` | https://github.com/yaahc/displaydoc |
| `doc-comment` | `0.3.4` | `MIT` | https://github.com/GuillaumeGomez/doc-comment |
| `dyn-clone` | `1.0.20` | `MIT OR Apache-2.0` | https://github.com/dtolnay/dyn-clone |
| `ed25519` | `2.2.3` | `Apache-2.0 OR MIT` | https://github.com/RustCrypto/signatures/tree/master/ed25519 |
| `ed25519-dalek` | `2.2.0` | `BSD-3-Clause` | https://github.com/dalek-cryptography/curve25519-dalek/tree/main/ed25519-dalek |
| `either` | `1.17.0` | `MIT OR Apache-2.0` | https://github.com/rayon-rs/either |
| `encoding_rs` | `0.8.35` | `(Apache-2.0 OR MIT) AND BSD-3-Clause` | https://github.com/hsivonen/encoding_rs |
| `equivalent` | `1.0.2` | `Apache-2.0 OR MIT` | https://github.com/indexmap-rs/equivalent |
| `errno` | `0.3.14` | `MIT OR Apache-2.0` | https://github.com/lambda-fairy/rust-errno |
| `ethnum` | `1.5.3` | `MIT OR Apache-2.0` | https://github.com/nlordell/ethnum-rs |
| `event-listener` | `2.5.3` | `Apache-2.0 OR MIT` | https://github.com/smol-rs/event-listener |
| `event-listener` | `5.4.2` | `Apache-2.0 OR MIT` | https://github.com/smol-rs/event-listener |
| `event-listener-strategy` | `0.5.4` | `Apache-2.0 OR MIT` | https://github.com/smol-rs/event-listener-strategy |
| `excelstream` | `0.20.2` | `MIT` | https://github.com/KSD-CO/excelstream |
| `executor-trait` | `2.1.2` | `Apache-2.0 OR MIT` | https://github.com/amqp-rs/executor-trait |
| `fallible-streaming-iterator` | `0.1.9` | `MIT/Apache-2.0` | https://github.com/sfackler/fallible-streaming-iterator |
| `fast-float2` | `0.2.3` | `MIT OR Apache-2.0` | https://github.com/Alexhuszagh/fast-float-rust |
| `fastrand` | `1.9.0` | `Apache-2.0 OR MIT` | https://github.com/smol-rs/fastrand |
| `fastrand` | `2.5.0` | `Apache-2.0 OR MIT` | https://github.com/smol-rs/fastrand |
| `fiat-crypto` | `0.2.9` | `см. исходный пакет` | см. `Cargo.lock` |
| `find-msvc-tools` | `0.1.9` | `MIT OR Apache-2.0` | https://github.com/rust-lang/cc-rs |
| `flagset` | `0.4.7` | `Apache-2.0` | https://github.com/enarx/flagset |
| `flate2` | `1.1.9` | `MIT OR Apache-2.0` | https://github.com/rust-lang/flate2-rs |
| `float-cmp` | `0.10.0` | `MIT` | https://github.com/mikedilger/float-cmp |
| `flume` | `0.11.1` | `Apache-2.0/MIT` | https://github.com/zesterer/flume |
| `fnv` | `1.0.7` | `Apache-2.0 / MIT` | https://github.com/servo/rust-fnv |
| `foldhash` | `0.1.5` | `Zlib` | https://github.com/orlp/foldhash |
| `foldhash` | `0.2.0` | `Zlib` | https://github.com/orlp/foldhash |
| `form_urlencoded` | `1.2.2` | `MIT OR Apache-2.0` | https://github.com/servo/rust-url |
| `fs4` | `0.13.1` | `MIT OR Apache-2.0` | https://github.com/al8n/fs4-rs |
| `futures` | `0.3.33` | `MIT OR Apache-2.0` | https://github.com/rust-lang/futures-rs |
| `futures-channel` | `0.3.33` | `MIT OR Apache-2.0` | https://github.com/rust-lang/futures-rs |
| `futures-core` | `0.3.33` | `MIT OR Apache-2.0` | https://github.com/rust-lang/futures-rs |
| `futures-executor` | `0.3.33` | `MIT OR Apache-2.0` | https://github.com/rust-lang/futures-rs |
| `futures-io` | `0.3.33` | `MIT OR Apache-2.0` | https://github.com/rust-lang/futures-rs |
| `futures-lite` | `1.13.0` | `Apache-2.0 OR MIT` | https://github.com/smol-rs/futures-lite |
| `futures-lite` | `2.6.1` | `Apache-2.0 OR MIT` | https://github.com/smol-rs/futures-lite |
| `futures-macro` | `0.3.33` | `MIT OR Apache-2.0` | https://github.com/rust-lang/futures-rs |
| `futures-sink` | `0.3.33` | `MIT OR Apache-2.0` | https://github.com/rust-lang/futures-rs |
| `futures-task` | `0.3.33` | `MIT OR Apache-2.0` | https://github.com/rust-lang/futures-rs |
| `futures-util` | `0.3.33` | `MIT OR Apache-2.0` | https://github.com/rust-lang/futures-rs |
| `generic-array` | `0.14.7` | `MIT` | https://github.com/fizyk20/generic-array.git |
| `getrandom` | `0.2.17` | `MIT OR Apache-2.0` | https://github.com/rust-random/getrandom |
| `getrandom` | `0.3.4` | `MIT OR Apache-2.0` | https://github.com/rust-random/getrandom |
| `getrandom` | `0.4.3` | `MIT OR Apache-2.0` | https://github.com/rust-random/getrandom |
| `gimli` | `0.32.3` | `см. исходный пакет` | см. `Cargo.lock` |
| `glob` | `0.3.4` | `MIT OR Apache-2.0` | https://github.com/rust-lang/glob |
| `h2` | `0.4.15` | `MIT` | https://github.com/hyperium/h2 |
| `half` | `2.7.1` | `MIT OR Apache-2.0` | https://github.com/VoidStarKat/half-rs |
| `halfbrown` | `0.4.0` | `Apache-2.0/MIT` | https://github.com/Licenser/halfbrown |
| `hashbrown` | `0.15.5` | `MIT OR Apache-2.0` | https://github.com/rust-lang/hashbrown |
| `hashbrown` | `0.16.1` | `MIT OR Apache-2.0` | https://github.com/rust-lang/hashbrown |
| `hashbrown` | `0.17.1` | `MIT OR Apache-2.0` | https://github.com/rust-lang/hashbrown |
| `heck` | `0.5.0` | `MIT OR Apache-2.0` | https://github.com/withoutboats/heck |
| `hermit-abi` | `0.3.9` | `см. исходный пакет` | см. `Cargo.lock` |
| `hermit-abi` | `0.5.2` | `см. исходный пакет` | см. `Cargo.lock` |
| `hex` | `0.4.3` | `MIT OR Apache-2.0` | https://github.com/KokaKiwi/rust-hex |
| `hmac` | `0.12.1` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/MACs |
| `home` | `0.5.12` | `MIT OR Apache-2.0` | https://github.com/rust-lang/cargo |
| `http` | `1.5.0` | `MIT OR Apache-2.0` | https://github.com/hyperium/http |
| `http-body` | `1.1.0` | `MIT` | https://github.com/hyperium/http-body |
| `http-body-util` | `0.1.4` | `MIT` | https://github.com/hyperium/http-body |
| `httparse` | `1.10.1` | `MIT OR Apache-2.0` | https://github.com/seanmonstar/httparse |
| `httpdate` | `1.0.3` | `MIT OR Apache-2.0` | https://github.com/pyfisch/httpdate |
| `humantime` | `2.4.0` | `MIT OR Apache-2.0` | https://github.com/chronotope/humantime |
| `hyper` | `1.11.0` | `MIT` | https://github.com/hyperium/hyper |
| `hyper-rustls` | `0.27.9` | `Apache-2.0 OR ISC OR MIT` | https://github.com/rustls/hyper-rustls |
| `hyper-util` | `0.1.20` | `MIT` | https://github.com/hyperium/hyper-util |
| `iana-time-zone` | `0.1.65` | `MIT OR Apache-2.0` | https://github.com/strawlab/iana-time-zone |
| `iana-time-zone-haiku` | `0.1.2` | `см. исходный пакет` | см. `Cargo.lock` |
| `icu_collections` | `2.2.0` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `icu_locale_core` | `2.2.0` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `icu_normalizer` | `2.2.0` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `icu_normalizer_data` | `2.2.0` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `icu_properties` | `2.2.0` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `icu_properties_data` | `2.2.0` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `icu_provider` | `2.2.0` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `idna` | `1.1.0` | `MIT OR Apache-2.0` | https://github.com/servo/rust-url/ |
| `idna_adapter` | `1.2.2` | `Apache-2.0 OR MIT` | https://github.com/hsivonen/idna_adapter |
| `indexmap` | `2.14.0` | `Apache-2.0 OR MIT` | https://github.com/indexmap-rs/indexmap |
| `indoc` | `2.0.7` | `см. исходный пакет` | см. `Cargo.lock` |
| `inout` | `0.1.4` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/utils |
| `instant` | `0.1.13` | `см. исходный пакет` | см. `Cargo.lock` |
| `io-lifetimes` | `1.0.11` | `Apache-2.0 WITH LLVM-exception OR Apache-2.0 OR MIT` | https://github.com/sunfishcode/io-lifetimes |
| `ipnet` | `2.12.1` | `MIT OR Apache-2.0` | https://github.com/krisprice/ipnet |
| `is_terminal_polyfill` | `1.70.2` | `MIT OR Apache-2.0` | https://github.com/polyfill-rs/is_terminal_polyfill |
| `itertools` | `0.14.0` | `MIT OR Apache-2.0` | https://github.com/rust-itertools/itertools |
| `itoa` | `1.0.18` | `MIT OR Apache-2.0` | https://github.com/dtolnay/itoa |
| `jobserver` | `0.1.35` | `MIT OR Apache-2.0` | https://github.com/rust-lang/jobserver-rs |
| `js-sys` | `0.3.103` | `см. исходный пакет` | см. `Cargo.lock` |
| `jsonpath_lib_polars_vendor` | `0.0.1` | `MIT` | https://github.com/freestrings/jsonpath |
| `lapin` | `2.5.5` | `MIT` | https://github.com/amqp-rs/lapin |
| `lazy_static` | `1.5.0` | `MIT OR Apache-2.0` | https://github.com/rust-lang-nursery/lazy-static.rs |
| `libc` | `0.2.189` | `MIT OR Apache-2.0` | https://github.com/rust-lang/libc |
| `libm` | `0.2.16` | `MIT` | https://github.com/rust-lang/compiler-builtins |
| `libmimalloc-sys` | `0.1.49` | `MIT` | https://github.com/purpleprotocol/mimalloc_rust/tree/master/libmimalloc-sys |
| `linux-raw-sys` | `0.12.1` | `Apache-2.0 WITH LLVM-exception OR Apache-2.0 OR MIT` | https://github.com/sunfishcode/linux-raw-sys |
| `linux-raw-sys` | `0.3.8` | `Apache-2.0 WITH LLVM-exception OR Apache-2.0 OR MIT` | https://github.com/sunfishcode/linux-raw-sys |
| `litemap` | `0.8.2` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `lock_api` | `0.4.14` | `MIT OR Apache-2.0` | https://github.com/Amanieu/parking_lot |
| `log` | `0.4.33` | `MIT OR Apache-2.0` | https://github.com/rust-lang/log |
| `lru-slab` | `0.1.2` | `MIT OR Apache-2.0 OR Zlib` | https://github.com/Ralith/lru-slab |
| `lz4` | `1.28.1` | `MIT` | https://github.com/10xGenomics/lz4-rs |
| `lz4-sys` | `1.11.1+lz4-1.10.0` | `MIT` | https://github.com/10xGenomics/lz4-rs |
| `machine-uid` | `0.5.4` | `MIT` | https://github.com/Hanaasagi/machine-uid |
| `matchers` | `0.2.0` | `MIT` | https://github.com/hawkw/matchers |
| `memchr` | `2.8.3` | `Unlicense OR MIT` | https://github.com/BurntSushi/memchr |
| `memmap2` | `0.9.11` | `MIT OR Apache-2.0` | https://github.com/RazrFalcon/memmap2-rs |
| `memoffset` | `0.9.1` | `см. исходный пакет` | см. `Cargo.lock` |
| `mimalloc` | `0.1.52` | `MIT` | https://github.com/purpleprotocol/mimalloc_rust |
| `minimal-lexical` | `0.2.1` | `MIT/Apache-2.0` | https://github.com/Alexhuszagh/minimal-lexical |
| `miniz_oxide` | `0.8.9` | `MIT OR Zlib OR Apache-2.0` | https://github.com/Frommi/miniz_oxide/tree/master/miniz_oxide |
| `mintex` | `0.1.4` | `см. исходный пакет` | см. `Cargo.lock` |
| `mio` | `1.2.2` | `MIT` | https://github.com/tokio-rs/mio |
| `nix` | `0.31.3` | `см. исходный пакет` | см. `Cargo.lock` |
| `nom` | `7.1.3` | `MIT` | https://github.com/Geal/nom |
| `now` | `0.1.3` | `MIT` | https://github.com/Kilerd/now |
| `ntapi` | `0.4.3` | `Apache-2.0 OR MIT` | https://github.com/MSxDOS/ntapi |
| `nu-ansi-term` | `0.50.3` | `MIT` | https://github.com/nushell/nu-ansi-term |
| `num-bigint` | `0.4.8` | `MIT OR Apache-2.0` | https://github.com/rust-num/num-bigint |
| `num-conv` | `0.2.2` | `MIT OR Apache-2.0` | https://github.com/jhpratt/num-conv |
| `num-derive` | `0.4.2` | `MIT OR Apache-2.0` | https://github.com/rust-num/num-derive |
| `num-integer` | `0.1.46` | `MIT OR Apache-2.0` | https://github.com/rust-num/num-integer |
| `num-traits` | `0.2.19` | `MIT OR Apache-2.0` | https://github.com/rust-num/num-traits |
| `num_cpus` | `1.17.0` | `MIT OR Apache-2.0` | https://github.com/seanmonstar/num_cpus |
| `num_threads` | `0.1.7` | `MIT OR Apache-2.0` | https://github.com/jhpratt/num_threads |
| `object` | `0.37.3` | `см. исходный пакет` | см. `Cargo.lock` |
| `object` | `0.39.1` | `Apache-2.0 OR MIT` | https://github.com/gimli-rs/object |
| `object_store` | `0.13.2` | `MIT/Apache-2.0` | https://github.com/apache/arrow-rs-object-store |
| `oid-registry` | `0.8.1` | `MIT OR Apache-2.0` | https://github.com/rusticata/oid-registry.git |
| `once_cell` | `1.21.4` | `MIT OR Apache-2.0` | https://github.com/matklad/once_cell |
| `once_cell_polyfill` | `1.70.2` | `MIT OR Apache-2.0` | https://github.com/polyfill-rs/once_cell_polyfill |
| `openssl-probe` | `0.1.6` | `MIT/Apache-2.0` | https://github.com/alexcrichton/openssl-probe |
| `openssl-probe` | `0.2.1` | `MIT OR Apache-2.0` | https://github.com/rustls/openssl-probe |
| `p12-keystore` | `0.1.5` | `MIT/Apache-2.0` | https://github.com/ancwrd1/p12-keystore |
| `parking` | `2.2.1` | `Apache-2.0 OR MIT` | https://github.com/smol-rs/parking |
| `parking_lot` | `0.12.5` | `MIT OR Apache-2.0` | https://github.com/Amanieu/parking_lot |
| `parking_lot_core` | `0.9.12` | `MIT OR Apache-2.0` | https://github.com/Amanieu/parking_lot |
| `pbkdf2` | `0.12.2` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/password-hashes/tree/master/pbkdf2 |
| `pem-rfc7468` | `0.7.0` | `Apache-2.0 OR MIT` | https://github.com/RustCrypto/formats/tree/master/pem-rfc7468 |
| `percent-encoding` | `2.3.2` | `MIT OR Apache-2.0` | https://github.com/servo/rust-url/ |
| `phf` | `0.12.1` | `MIT` | https://github.com/rust-phf/rust-phf |
| `phf_shared` | `0.12.1` | `MIT` | https://github.com/rust-phf/rust-phf |
| `pin-project-lite` | `0.2.17` | `Apache-2.0 OR MIT` | https://github.com/taiki-e/pin-project-lite |
| `pinky-swear` | `6.2.1` | `BSD-2-Clause` | https://github.com/amqp-rs/pinky-swear |
| `piper` | `0.2.5` | `MIT OR Apache-2.0` | https://github.com/smol-rs/piper |
| `pkcs12` | `0.1.0` | `Apache-2.0 OR MIT` | https://github.com/RustCrypto/formats/tree/master/pkcs12 |
| `pkcs5` | `0.7.1` | `Apache-2.0 OR MIT` | https://github.com/RustCrypto/formats/tree/master/pkcs5 |
| `pkcs8` | `0.10.2` | `Apache-2.0 OR MIT` | https://github.com/RustCrypto/formats/tree/master/pkcs8 |
| `pkg-config` | `0.3.33` | `MIT OR Apache-2.0` | https://github.com/rust-lang/pkg-config-rs |
| `planus` | `1.1.1` | `MIT/Apache-2.0` | https://github.com/planus-org/planus |
| `polars` | `0.53.0` | `MIT` | https://github.com/pola-rs/polars |
| `polars-arrow` | `0.53.0` | `MIT AND Apache-2.0` | https://github.com/pola-rs/polars |
| `polars-arrow-format` | `0.2.1` | `Apache-2.0` | https://github.com/pola-rs/arrow-format |
| `polars-buffer` | `0.53.0` | `MIT` | https://github.com/pola-rs/polars |
| `polars-compute` | `0.53.0` | `MIT` | https://github.com/pola-rs/polars |
| `polars-core` | `0.53.0` | `MIT` | https://github.com/pola-rs/polars |
| `polars-dtype` | `0.53.0` | `MIT` | https://github.com/pola-rs/polars |
| `polars-error` | `0.53.0` | `MIT` | https://github.com/pola-rs/polars |
| `polars-expr` | `0.53.0` | `MIT` | https://github.com/pola-rs/polars |
| `polars-ffi` | `0.53.0` | `см. исходный пакет` | см. `Cargo.lock` |
| `polars-io` | `0.53.0` | `MIT` | https://github.com/pola-rs/polars |
| `polars-json` | `0.53.0` | `MIT` | https://github.com/pola-rs/polars |
| `polars-lazy` | `0.53.0` | `MIT` | https://github.com/pola-rs/polars |
| `polars-mem-engine` | `0.53.0` | `MIT` | https://github.com/pola-rs/polars |
| `polars-ops` | `0.53.0` | `MIT` | https://github.com/pola-rs/polars |
| `polars-parquet` | `0.53.0` | `MIT AND Apache-2.0` | https://github.com/pola-rs/polars |
| `polars-parquet-format` | `0.1.0` | `MIT AND Apache-2.0` | https://github.com/pola-rs/parquet-format |
| `polars-plan` | `0.53.0` | `MIT` | https://github.com/pola-rs/polars |
| `polars-row` | `0.53.0` | `MIT` | https://github.com/pola-rs/polars |
| `polars-schema` | `0.53.0` | `MIT` | https://github.com/pola-rs/polars |
| `polars-sql` | `0.53.0` | `MIT` | https://github.com/pola-rs/polars |
| `polars-stream` | `0.53.0` | `MIT` | https://github.com/pola-rs/polars |
| `polars-time` | `0.53.0` | `MIT` | https://github.com/pola-rs/polars |
| `polars-utils` | `0.53.0` | `MIT` | https://github.com/pola-rs/polars |
| `polling` | `2.8.0` | `Apache-2.0 OR MIT` | https://github.com/smol-rs/polling |
| `polling` | `3.11.0` | `Apache-2.0 OR MIT` | https://github.com/smol-rs/polling |
| `portable-atomic` | `1.14.0` | `см. исходный пакет` | см. `Cargo.lock` |
| `potential_utf` | `0.1.5` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `powerfmt` | `0.2.0` | `MIT OR Apache-2.0` | https://github.com/jhpratt/powerfmt |
| `ppv-lite86` | `0.2.21` | `MIT OR Apache-2.0` | https://github.com/cryptocorrosion/cryptocorrosion |
| `proc-macro2` | `1.0.107` | `MIT OR Apache-2.0` | https://github.com/dtolnay/proc-macro2 |
| `psm` | `0.1.32` | `MIT OR Apache-2.0` | https://github.com/rust-lang/stacker/ |
| `pyo3` | `0.27.2` | `см. исходный пакет` | см. `Cargo.lock` |
| `pyo3-build-config` | `0.27.2` | `см. исходный пакет` | см. `Cargo.lock` |
| `pyo3-ffi` | `0.27.2` | `см. исходный пакет` | см. `Cargo.lock` |
| `pyo3-macros` | `0.27.2` | `см. исходный пакет` | см. `Cargo.lock` |
| `pyo3-macros-backend` | `0.27.2` | `см. исходный пакет` | см. `Cargo.lock` |
| `pyo3-polars` | `0.26.0` | `см. исходный пакет` | см. `Cargo.lock` |
| `quick-xml` | `0.39.4` | `MIT` | https://github.com/tafia/quick-xml |
| `quick-xml` | `0.42.0` | `MIT` | https://github.com/tafia/quick-xml |
| `quinn` | `0.11.11` | `MIT OR Apache-2.0` | https://github.com/quinn-rs/quinn |
| `quinn-proto` | `0.11.16` | `MIT OR Apache-2.0` | https://github.com/quinn-rs/quinn |
| `quinn-udp` | `0.5.15` | `MIT OR Apache-2.0` | https://github.com/quinn-rs/quinn |
| `quote` | `1.0.47` | `MIT OR Apache-2.0` | https://github.com/dtolnay/quote |
| `r-efi` | `5.3.0` | `см. исходный пакет` | см. `Cargo.lock` |
| `r-efi` | `6.0.0` | `см. исходный пакет` | см. `Cargo.lock` |
| `rand` | `0.10.2` | `MIT OR Apache-2.0` | https://github.com/rust-random/rand |
| `rand` | `0.9.5` | `MIT OR Apache-2.0` | https://github.com/rust-random/rand |
| `rand_chacha` | `0.9.0` | `MIT OR Apache-2.0` | https://github.com/rust-random/rand |
| `rand_core` | `0.10.1` | `MIT OR Apache-2.0` | https://github.com/rust-random/rand_core |
| `rand_core` | `0.6.4` | `MIT OR Apache-2.0` | https://github.com/rust-random/rand |
| `rand_core` | `0.9.5` | `MIT OR Apache-2.0` | https://github.com/rust-random/rand |
| `rand_distr` | `0.5.1` | `MIT OR Apache-2.0` | https://github.com/rust-random/rand_distr |
| `rand_pcg` | `0.10.2` | `MIT OR Apache-2.0` | https://github.com/rust-random/rngs |
| `raw-cpuid` | `11.6.0` | `MIT` | https://github.com/gz/rust-cpuid |
| `rayon` | `1.12.0` | `MIT OR Apache-2.0` | https://github.com/rayon-rs/rayon |
| `rayon-core` | `1.13.0` | `MIT OR Apache-2.0` | https://github.com/rayon-rs/rayon |
| `rc2` | `0.8.1` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/block-ciphers |
| `reactor-trait` | `1.1.0` | `Apache-2.0 OR MIT` | https://github.com/amqp-rs/executor-trait |
| `recursive` | `0.1.1` | `MIT` | https://github.com/orlp/recursive |
| `recursive-proc-macro-impl` | `0.1.1` | `MIT` | https://github.com/orlp/recursive |
| `redis` | `1.5.0` | `BSD-3-Clause` | https://github.com/redis-rs/redis-rs |
| `redox_syscall` | `0.5.18` | `см. исходный пакет` | см. `Cargo.lock` |
| `ref-cast` | `1.0.26` | `MIT OR Apache-2.0` | https://github.com/dtolnay/ref-cast |
| `ref-cast-impl` | `1.0.26` | `MIT OR Apache-2.0` | https://github.com/dtolnay/ref-cast |
| `regex` | `1.13.1` | `MIT OR Apache-2.0` | https://github.com/rust-lang/regex |
| `regex-automata` | `0.4.16` | `MIT OR Apache-2.0` | https://github.com/rust-lang/regex |
| `regex-syntax` | `0.8.11` | `MIT OR Apache-2.0` | https://github.com/rust-lang/regex |
| `reqwest` | `0.12.28` | `MIT OR Apache-2.0` | https://github.com/seanmonstar/reqwest |
| `ring` | `0.17.14` | `Apache-2.0 AND ISC` | https://github.com/briansmith/ring |
| `rmp` | `0.8.15` | `MIT` | https://github.com/3Hren/msgpack-rust |
| `rmp-serde` | `1.3.1` | `MIT` | https://github.com/3Hren/msgpack-rust |
| `rust_xlsxwriter` | `0.102.0` | `MIT OR Apache-2.0` | https://github.com/jmcnamara/rust_xlsxwriter |
| `rustc-demangle` | `0.1.28` | `см. исходный пакет` | см. `Cargo.lock` |
| `rustc-hash` | `1.1.0` | `см. исходный пакет` | см. `Cargo.lock` |
| `rustc-hash` | `2.1.3` | `Apache-2.0 OR MIT` | https://github.com/rust-lang/rustc-hash |
| `rustc_version` | `0.4.1` | `MIT OR Apache-2.0` | https://github.com/djc/rustc-version-rs |
| `rusticata-macros` | `4.1.0` | `MIT/Apache-2.0` | https://github.com/rusticata/rusticata-macros.git |
| `rustix` | `0.37.28` | `Apache-2.0 WITH LLVM-exception OR Apache-2.0 OR MIT` | https://github.com/bytecodealliance/rustix |
| `rustix` | `1.1.4` | `Apache-2.0 WITH LLVM-exception OR Apache-2.0 OR MIT` | https://github.com/bytecodealliance/rustix |
| `rustls` | `0.23.43` | `Apache-2.0 OR ISC OR MIT` | https://github.com/rustls/rustls |
| `rustls-connector` | `0.20.2` | `BSD-2-Clause` | https://github.com/amqp-rs/rustls-connector |
| `rustls-native-certs` | `0.7.3` | `Apache-2.0 OR ISC OR MIT` | https://github.com/rustls/rustls-native-certs |
| `rustls-native-certs` | `0.8.4` | `Apache-2.0 OR ISC OR MIT` | https://github.com/rustls/rustls-native-certs |
| `rustls-pemfile` | `2.2.0` | `Apache-2.0 OR ISC OR MIT` | https://github.com/rustls/pemfile |
| `rustls-pki-types` | `1.15.1` | `MIT OR Apache-2.0` | https://github.com/rustls/pki-types |
| `rustls-webpki` | `0.103.13` | `ISC` | https://github.com/rustls/webpki |
| `rustversion` | `1.0.23` | `MIT OR Apache-2.0` | https://github.com/dtolnay/rustversion |
| `ryu` | `1.0.23` | `Apache-2.0 OR BSL-1.0` | https://github.com/dtolnay/ryu |
| `s-zip` | `0.8.0` | `MIT` | https://github.com/KSD-CO/s-zip |
| `salsa20` | `0.10.2` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/stream-ciphers |
| `same-file` | `1.0.6` | `Unlicense/MIT` | https://github.com/BurntSushi/same-file |
| `schannel` | `0.1.29` | `MIT` | https://github.com/steffengy/schannel-rs |
| `scopeguard` | `1.2.0` | `MIT OR Apache-2.0` | https://github.com/bluss/scopeguard |
| `scrypt` | `0.11.0` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/password-hashes/tree/master/scrypt |
| `security-framework` | `2.11.1` | `см. исходный пакет` | см. `Cargo.lock` |
| `security-framework` | `3.7.0` | `см. исходный пакет` | см. `Cargo.lock` |
| `security-framework-sys` | `2.17.0` | `см. исходный пакет` | см. `Cargo.lock` |
| `semver` | `1.0.28` | `MIT OR Apache-2.0` | https://github.com/dtolnay/semver |
| `serde` | `1.0.229` | `MIT OR Apache-2.0` | https://github.com/serde-rs/serde |
| `serde_core` | `1.0.229` | `MIT OR Apache-2.0` | https://github.com/serde-rs/serde |
| `serde_derive` | `1.0.229` | `MIT OR Apache-2.0` | https://github.com/serde-rs/serde |
| `serde_json` | `1.0.151` | `MIT OR Apache-2.0` | https://github.com/serde-rs/json |
| `serde_spanned` | `1.1.1` | `MIT OR Apache-2.0` | https://github.com/toml-rs/toml |
| `serde_stacker` | `0.1.14` | `MIT OR Apache-2.0` | https://github.com/dtolnay/serde-stacker |
| `serde_urlencoded` | `0.7.1` | `MIT/Apache-2.0` | https://github.com/nox/serde_urlencoded |
| `sha1` | `0.10.7` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/hashes |
| `sha1_smol` | `1.0.1` | `BSD-3-Clause` | https://github.com/mitsuhiko/sha1-smol |
| `sha2` | `0.10.9` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/hashes |
| `sharded-slab` | `0.1.7` | `MIT` | https://github.com/hawkw/sharded-slab |
| `shlex` | `2.0.1` | `MIT OR Apache-2.0` | https://github.com/comex/rust-shlex |
| `signal-hook` | `0.4.4` | `MIT OR Apache-2.0` | https://github.com/vorner/signal-hook |
| `signal-hook-registry` | `1.4.8` | `MIT OR Apache-2.0` | https://github.com/vorner/signal-hook |
| `signature` | `2.2.0` | `Apache-2.0 OR MIT` | https://github.com/RustCrypto/traits/tree/master/signature |
| `simd-adler32` | `0.3.10` | `MIT` | https://github.com/mcountryman/simd-adler32 |
| `simd-json` | `0.17.3` | `Apache-2.0 OR MIT` | https://github.com/simd-lite/simd-json |
| `simdutf8` | `0.1.5` | `MIT OR Apache-2.0` | https://github.com/rusticstuff/simdutf8 |
| `siphasher` | `1.0.3` | `MIT/Apache-2.0` | https://github.com/jedisct1/rust-siphash |
| `slab` | `0.4.12` | `MIT` | https://github.com/tokio-rs/slab |
| `slotmap` | `1.1.1` | `Zlib` | https://github.com/orlp/slotmap |
| `smallvec` | `1.15.2` | `MIT OR Apache-2.0` | https://github.com/servo/rust-smallvec |
| `snap` | `1.1.2` | `BSD-3-Clause` | https://github.com/BurntSushi/rust-snappy |
| `socket2` | `0.4.10` | `MIT OR Apache-2.0` | https://github.com/rust-lang/socket2 |
| `socket2` | `0.6.5` | `MIT OR Apache-2.0` | https://github.com/rust-lang/socket2 |
| `spin` | `0.9.9` | `MIT` | https://github.com/mvdnes/spin-rs.git |
| `spki` | `0.7.3` | `Apache-2.0 OR MIT` | https://github.com/RustCrypto/formats/tree/master/spki |
| `sqlparser` | `0.60.0` | `Apache-2.0` | https://github.com/apache/datafusion-sqlparser-rs |
| `sqlparser_derive` | `0.4.0` | `Apache-2.0` | https://github.com/sqlparser-rs/sqlparser-rs |
| `stable_deref_trait` | `1.2.1` | `MIT OR Apache-2.0` | https://github.com/storyyeller/stable_deref_trait |
| `stacker` | `0.1.25` | `MIT OR Apache-2.0` | https://github.com/rust-lang/stacker |
| `static_assertions` | `1.1.0` | `MIT OR Apache-2.0` | https://github.com/nvzqz/static-assertions-rs |
| `streaming-decompression` | `0.1.2` | `Apache-2.0` | https://github.com/jorgecarleitao/streaming-decompressor |
| `streaming-iterator` | `0.1.9` | `MIT OR Apache-2.0` | https://github.com/sfackler/streaming-iterator |
| `strength_reduce` | `0.2.4` | `MIT OR Apache-2.0` | http://github.com/ejmahler/strength_reduce |
| `strsim` | `0.11.1` | `MIT` | https://github.com/rapidfuzz/strsim-rs |
| `strum_macros` | `0.27.2` | `MIT` | https://github.com/Peternator7/strum |
| `subtle` | `2.6.1` | `BSD-3-Clause` | https://github.com/dalek-cryptography/subtle |
| `syn` | `2.0.119` | `MIT OR Apache-2.0` | https://github.com/dtolnay/syn |
| `syn` | `3.0.3` | `MIT OR Apache-2.0` | https://github.com/dtolnay/syn |
| `sync_wrapper` | `1.0.2` | `Apache-2.0` | https://github.com/Actyx/sync_wrapper |
| `synstructure` | `0.13.2` | `MIT` | https://github.com/mystor/synstructure |
| `sysinfo` | `0.30.13` | `MIT` | https://github.com/GuillaumeGomez/sysinfo |
| `target-lexicon` | `0.13.5` | `см. исходный пакет` | см. `Cargo.lock` |
| `tcp-stream` | `0.28.0` | `BSD-2-Clause` | https://github.com/amqp-rs/tcp-stream |
| `tempfile` | `3.27.0` | `MIT OR Apache-2.0` | https://github.com/Stebalien/tempfile |
| `thiserror` | `1.0.69` | `см. исходный пакет` | см. `Cargo.lock` |
| `thiserror` | `2.0.19` | `MIT OR Apache-2.0` | https://github.com/dtolnay/thiserror |
| `thiserror-impl` | `1.0.69` | `см. исходный пакет` | см. `Cargo.lock` |
| `thiserror-impl` | `2.0.19` | `MIT OR Apache-2.0` | https://github.com/dtolnay/thiserror |
| `thousands` | `0.2.0` | `см. исходный пакет` | см. `Cargo.lock` |
| `thread_local` | `1.1.10` | `MIT OR Apache-2.0` | https://github.com/Amanieu/thread_local-rs |
| `time` | `0.3.55` | `MIT OR Apache-2.0` | https://github.com/time-rs/time |
| `time-core` | `0.1.9` | `MIT OR Apache-2.0` | https://github.com/time-rs/time |
| `time-macros` | `0.2.32` | `MIT OR Apache-2.0` | https://github.com/time-rs/time |
| `tiny_http` | `0.12.0` | `MIT OR Apache-2.0` | https://github.com/tiny-http/tiny-http |
| `tinystr` | `0.8.3` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `tinyvec` | `1.12.0` | `Zlib OR Apache-2.0 OR MIT` | https://github.com/Lokathor/tinyvec |
| `tinyvec_macros` | `0.1.1` | `MIT OR Apache-2.0 OR Zlib` | https://github.com/Soveu/tinyvec_macros |
| `tokio` | `1.53.1` | `MIT` | https://github.com/tokio-rs/tokio |
| `tokio-macros` | `2.7.2` | `MIT` | https://github.com/tokio-rs/tokio |
| `tokio-rustls` | `0.26.4` | `MIT OR Apache-2.0` | https://github.com/rustls/tokio-rustls |
| `tokio-util` | `0.7.19` | `MIT` | https://github.com/tokio-rs/tokio |
| `toml` | `1.1.4+spec-1.1.0` | `MIT OR Apache-2.0` | https://github.com/toml-rs/toml |
| `toml_datetime` | `1.1.1+spec-1.1.0` | `MIT OR Apache-2.0` | https://github.com/toml-rs/toml |
| `toml_parser` | `1.1.3+spec-1.1.0` | `MIT OR Apache-2.0` | https://github.com/toml-rs/toml |
| `toml_writer` | `1.1.2+spec-1.1.0` | `MIT OR Apache-2.0` | https://github.com/toml-rs/toml |
| `tower` | `0.5.3` | `MIT` | https://github.com/tower-rs/tower |
| `tower-http` | `0.6.11` | `MIT` | https://github.com/tower-rs/tower-http |
| `tower-layer` | `0.3.3` | `MIT` | https://github.com/tower-rs/tower |
| `tower-service` | `0.3.3` | `MIT` | https://github.com/tower-rs/tower |
| `tracing` | `0.1.44` | `MIT` | https://github.com/tokio-rs/tracing |
| `tracing-attributes` | `0.1.31` | `MIT` | https://github.com/tokio-rs/tracing |
| `tracing-core` | `0.1.36` | `MIT` | https://github.com/tokio-rs/tracing |
| `tracing-log` | `0.2.0` | `MIT` | https://github.com/tokio-rs/tracing |
| `tracing-serde` | `0.2.0` | `MIT` | https://github.com/tokio-rs/tracing |
| `tracing-subscriber` | `0.3.23` | `MIT` | https://github.com/tokio-rs/tracing |
| `try-lock` | `0.2.5` | `MIT` | https://github.com/seanmonstar/try-lock |
| `typed-path` | `0.13.0` | `MIT OR Apache-2.0` | https://github.com/chipsenkbeil/typed-path |
| `typenum` | `1.20.1` | `MIT OR Apache-2.0` | https://github.com/paholg/typenum |
| `unicode-ident` | `1.0.24` | `(MIT OR Apache-2.0) AND Unicode-3.0` | https://github.com/dtolnay/unicode-ident |
| `unicode-normalization` | `0.1.25` | `MIT OR Apache-2.0` | https://github.com/unicode-rs/unicode-normalization |
| `unicode-reverse` | `1.0.9` | `MIT OR Apache-2.0` | https://github.com/mbrubeck/unicode-reverse |
| `unicode-segmentation` | `1.13.3` | `MIT OR Apache-2.0` | https://github.com/unicode-rs/unicode-segmentation |
| `unindent` | `0.2.4` | `см. исходный пакет` | см. `Cargo.lock` |
| `untrusted` | `0.9.0` | `ISC` | https://github.com/briansmith/untrusted |
| `unty` | `0.0.4` | `MIT OR Apache-2.0` | https://github.com/bincode-org/unty |
| `url` | `2.5.8` | `MIT OR Apache-2.0` | https://github.com/servo/rust-url |
| `utf8_iter` | `1.0.4` | `Apache-2.0 OR MIT` | https://github.com/hsivonen/utf8_iter |
| `utf8parse` | `0.2.2` | `Apache-2.0 OR MIT` | https://github.com/alacritty/vte |
| `uuid` | `1.24.0` | `Apache-2.0 OR MIT` | https://github.com/uuid-rs/uuid |
| `valuable` | `0.1.1` | `см. исходный пакет` | см. `Cargo.lock` |
| `value-trait` | `0.12.2` | `Apache-2.0/MIT` | https://github.com/simd-lite/value-trait |
| `version_check` | `0.9.5` | `MIT/Apache-2.0` | https://github.com/SergioBenitez/version_check |
| `virtue` | `0.0.18` | `MIT` | https://github.com/bincode-org/virtue |
| `waker-fn` | `1.2.0` | `Apache-2.0 OR MIT` | https://github.com/smol-rs/waker-fn |
| `walkdir` | `2.5.0` | `Unlicense/MIT` | https://github.com/BurntSushi/walkdir |
| `want` | `0.3.1` | `MIT` | https://github.com/seanmonstar/want |
| `wasi` | `0.11.1+wasi-snapshot-preview1` | `см. исходный пакет` | см. `Cargo.lock` |
| `wasip2` | `1.0.4+wasi-0.2.12` | `см. исходный пакет` | см. `Cargo.lock` |
| `wasm-bindgen` | `0.2.126` | `см. исходный пакет` | см. `Cargo.lock` |
| `wasm-bindgen-futures` | `0.4.76` | `см. исходный пакет` | см. `Cargo.lock` |
| `wasm-bindgen-macro` | `0.2.126` | `см. исходный пакет` | см. `Cargo.lock` |
| `wasm-bindgen-macro-support` | `0.2.126` | `см. исходный пакет` | см. `Cargo.lock` |
| `wasm-bindgen-shared` | `0.2.126` | `см. исходный пакет` | см. `Cargo.lock` |
| `wasm-streams` | `0.4.2` | `см. исходный пакет` | см. `Cargo.lock` |
| `web-sys` | `0.3.103` | `см. исходный пакет` | см. `Cargo.lock` |
| `web-time` | `1.1.0` | `MIT OR Apache-2.0` | https://github.com/daxpedda/web-time |
| `winapi` | `0.3.9` | `MIT/Apache-2.0` | https://github.com/retep998/winapi-rs |
| `winapi-i686-pc-windows-gnu` | `0.4.0` | `см. исходный пакет` | см. `Cargo.lock` |
| `winapi-util` | `0.1.11` | `Unlicense OR MIT` | https://github.com/BurntSushi/winapi-util |
| `winapi-x86_64-pc-windows-gnu` | `0.4.0` | `MIT/Apache-2.0` | https://github.com/retep998/winapi-rs |
| `windows` | `0.52.0` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-core` | `0.52.0` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-core` | `0.62.2` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-implement` | `0.60.2` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-interface` | `0.59.3` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-link` | `0.1.3` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-link` | `0.2.1` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-registry` | `0.6.1` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-result` | `0.4.1` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-strings` | `0.5.1` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-sys` | `0.48.0` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-sys` | `0.52.0` | `см. исходный пакет` | см. `Cargo.lock` |
| `windows-sys` | `0.59.0` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-sys` | `0.61.2` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-targets` | `0.48.5` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-targets` | `0.52.6` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows_aarch64_gnullvm` | `0.48.5` | `см. исходный пакет` | см. `Cargo.lock` |
| `windows_aarch64_gnullvm` | `0.52.6` | `см. исходный пакет` | см. `Cargo.lock` |
| `windows_aarch64_msvc` | `0.48.5` | `см. исходный пакет` | см. `Cargo.lock` |
| `windows_aarch64_msvc` | `0.52.6` | `см. исходный пакет` | см. `Cargo.lock` |
| `windows_i686_gnu` | `0.48.5` | `см. исходный пакет` | см. `Cargo.lock` |
| `windows_i686_gnu` | `0.52.6` | `см. исходный пакет` | см. `Cargo.lock` |
| `windows_i686_gnullvm` | `0.52.6` | `см. исходный пакет` | см. `Cargo.lock` |
| `windows_i686_msvc` | `0.48.5` | `см. исходный пакет` | см. `Cargo.lock` |
| `windows_i686_msvc` | `0.52.6` | `см. исходный пакет` | см. `Cargo.lock` |
| `windows_x86_64_gnu` | `0.48.5` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows_x86_64_gnu` | `0.52.6` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows_x86_64_gnullvm` | `0.48.5` | `см. исходный пакет` | см. `Cargo.lock` |
| `windows_x86_64_gnullvm` | `0.52.6` | `см. исходный пакет` | см. `Cargo.lock` |
| `windows_x86_64_msvc` | `0.48.5` | `см. исходный пакет` | см. `Cargo.lock` |
| `windows_x86_64_msvc` | `0.52.6` | `см. исходный пакет` | см. `Cargo.lock` |
| `winnow` | `1.0.4` | `MIT` | https://github.com/winnow-rs/winnow |
| `wit-bindgen` | `0.57.1` | `см. исходный пакет` | см. `Cargo.lock` |
| `writeable` | `0.6.3` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `x509-cert` | `0.2.5` | `Apache-2.0 OR MIT` | https://github.com/RustCrypto/formats/tree/master/x509-cert |
| `x509-parser` | `0.17.0` | `MIT OR Apache-2.0` | https://github.com/rusticata/x509-parser.git |
| `xxhash-rust` | `0.8.18` | `BSL-1.0` | https://github.com/DoumanAsh/xxhash-rust |
| `yoke` | `0.8.3` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `yoke-derive` | `0.8.2` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `zerocopy` | `0.8.55` | `BSD-2-Clause OR Apache-2.0 OR MIT` | https://github.com/google/zerocopy |
| `zerocopy-derive` | `0.8.55` | `BSD-2-Clause OR Apache-2.0 OR MIT` | https://github.com/google/zerocopy |
| `zerofrom` | `0.1.8` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `zerofrom-derive` | `0.1.7` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `zeroize` | `1.9.0` | `Apache-2.0 OR MIT` | https://github.com/RustCrypto/utils |
| `zeroize_derive` | `1.5.0` | `Apache-2.0 OR MIT` | https://github.com/RustCrypto/utils |
| `zerotrie` | `0.2.4` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `zerovec` | `0.11.6` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `zerovec-derive` | `0.11.3` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `zip` | `9.5.0` | `MIT` | https://github.com/zip-rs/zip2 |
| `zlib-rs` | `0.6.7` | `Zlib` | https://github.com/trifectatechfoundation/zlib-rs |
| `zmij` | `1.0.23` | `MIT` | https://github.com/dtolnay/zmij |
| `zopfli` | `0.8.3` | `Apache-2.0` | https://github.com/zopfli-rs/zopfli |
| `zstd` | `0.13.3` | `MIT` | https://github.com/gyscos/zstd-rs |
| `zstd-safe` | `7.2.4` | `MIT OR Apache-2.0` | https://github.com/gyscos/zstd-rs |
| `zstd-sys` | `2.0.16+zstd.1.5.7` | `MIT/Apache-2.0` | https://github.com/gyscos/zstd-rs |

## Go-компоненты

| Компонент | Версия | Лицензия | Источник |
|---|---:|---|---|
| `cel.dev/expr` | `v0.25.2` | `см. исходный пакет` | https://cel.dev/expr |
| `cloud.google.com/go/auth` | `v0.18.2` | `см. исходный пакет` | https://cloud.google.com/go/auth |
| `cloud.google.com/go/compute/metadata` | `v0.9.0` | `см. исходный пакет` | https://cloud.google.com/go/compute/metadata |
| `github.com/alecthomas/kingpin/v2` | `v2.4.0` | `см. исходный пакет` | https://github.com/alecthomas/kingpin/v2 |
| `github.com/alecthomas/units` | `v0.0.0-20240927000941-0f3dac36c52b` | `см. исходный пакет` | https://github.com/alecthomas/units |
| `github.com/alicebob/miniredis/v2` | `v2.38.0` | `MIT` | https://github.com/alicebob/miniredis/v2 |
| `github.com/antihax/optional` | `v1.0.0` | `см. исходный пакет` | https://github.com/antihax/optional |
| `github.com/beorn7/perks` | `v1.0.1` | `MIT` | https://github.com/beorn7/perks |
| `github.com/bsm/ginkgo/v2` | `v2.12.0` | `см. исходный пакет` | https://github.com/bsm/ginkgo/v2 |
| `github.com/bsm/gomega` | `v1.27.10` | `см. исходный пакет` | https://github.com/bsm/gomega |
| `github.com/cenkalti/backoff/v5` | `v5.0.3` | `MIT` | https://github.com/cenkalti/backoff/v5 |
| `github.com/cespare/xxhash/v2` | `v2.3.0` | `MIT` | https://github.com/cespare/xxhash/v2 |
| `github.com/chzyer/logex` | `v1.1.10` | `см. исходный пакет` | https://github.com/chzyer/logex |
| `github.com/chzyer/readline` | `v0.0.0-20180603132655-2972be24d48e` | `см. исходный пакет` | https://github.com/chzyer/readline |
| `github.com/chzyer/test` | `v0.0.0-20180213035817-a1ea475d72b1` | `см. исходный пакет` | https://github.com/chzyer/test |
| `github.com/cncf/xds/go` | `v0.0.0-20260202195803-dba9d589def2` | `см. исходный пакет` | https://github.com/cncf/xds/go |
| `github.com/cpuguy83/go-md2man/v2` | `v2.0.0-20190314233015-f79a8a8ca69d` | `см. исходный пакет` | https://github.com/cpuguy83/go-md2man/v2 |
| `github.com/creack/pty` | `v1.1.9` | `см. исходный пакет` | https://github.com/creack/pty |
| `github.com/davecgh/go-spew` | `v1.1.1` | `см. исходный пакет` | https://github.com/davecgh/go-spew |
| `github.com/dustin/go-humanize` | `v1.0.1` | `MIT` | https://github.com/dustin/go-humanize |
| `github.com/envoyproxy/go-control-plane` | `v0.14.0` | `см. исходный пакет` | https://github.com/envoyproxy/go-control-plane |
| `github.com/envoyproxy/go-control-plane/envoy` | `v1.37.0` | `см. исходный пакет` | https://github.com/envoyproxy/go-control-plane/envoy |
| `github.com/envoyproxy/go-control-plane/ratelimit` | `v0.1.0` | `см. исходный пакет` | https://github.com/envoyproxy/go-control-plane/ratelimit |
| `github.com/envoyproxy/protoc-gen-validate` | `v1.3.3` | `см. исходный пакет` | https://github.com/envoyproxy/protoc-gen-validate |
| `github.com/felixge/httpsnoop` | `v1.0.4` | `см. исходный пакет` | https://github.com/felixge/httpsnoop |
| `github.com/frankban/quicktest` | `v1.14.6` | `см. исходный пакет` | https://github.com/frankban/quicktest |
| `github.com/fsnotify/fsnotify` | `v1.9.0` | `BSD-3-Clause` | https://github.com/fsnotify/fsnotify |
| `github.com/go-jose/go-jose/v4` | `v4.1.4` | `см. исходный пакет` | https://github.com/go-jose/go-jose/v4 |
| `github.com/go-logr/logr` | `v1.4.4` | `Apache-2.0` | https://github.com/go-logr/logr |
| `github.com/go-logr/stdr` | `v1.2.2` | `Apache-2.0` | https://github.com/go-logr/stdr |
| `github.com/go-ole/go-ole` | `v1.2.6` | `MIT` | https://github.com/go-ole/go-ole |
| `github.com/go-openapi/jsonpointer` | `v0.19.6` | `Apache-2.0` | https://github.com/go-openapi/jsonpointer |
| `github.com/go-openapi/jsonreference` | `v0.20.2` | `Apache-2.0` | https://github.com/go-openapi/jsonreference |
| `github.com/go-openapi/spec` | `v0.20.9` | `Apache-2.0` | https://github.com/go-openapi/spec |
| `github.com/go-openapi/swag` | `v0.22.3` | `Apache-2.0` | https://github.com/go-openapi/swag |
| `github.com/go-viper/mapstructure/v2` | `v2.4.0` | `MIT` | https://github.com/go-viper/mapstructure/v2 |
| `github.com/golang-jwt/jwt/v5` | `v5.3.1` | `см. исходный пакет` | https://github.com/golang-jwt/jwt/v5 |
| `github.com/golang/glog` | `v1.2.5` | `см. исходный пакет` | https://github.com/golang/glog |
| `github.com/golang/protobuf` | `v1.5.4` | `см. исходный пакет` | https://github.com/golang/protobuf |
| `github.com/google/go-cmp` | `v0.7.0` | `см. исходный пакет` | https://github.com/google/go-cmp |
| `github.com/google/gofuzz` | `v1.2.0` | `см. исходный пакет` | https://github.com/google/gofuzz |
| `github.com/google/pprof` | `v0.0.0-20250317173921-a4b03ec1a45e` | `см. исходный пакет` | https://github.com/google/pprof |
| `github.com/google/s2a-go` | `v0.1.9` | `см. исходный пакет` | https://github.com/google/s2a-go |
| `github.com/google/uuid` | `v1.6.0` | `BSD-3-Clause` | https://github.com/google/uuid |
| `github.com/googleapis/enterprise-certificate-proxy` | `v0.3.11` | `см. исходный пакет` | https://github.com/googleapis/enterprise-certificate-proxy |
| `github.com/googleapis/gax-go/v2` | `v2.17.0` | `см. исходный пакет` | https://github.com/googleapis/gax-go/v2 |
| `github.com/GoogleCloudPlatform/opentelemetry-operations-go/detectors/gcp` | `v1.33.0` | `см. исходный пакет` | https://github.com/GoogleCloudPlatform/opentelemetry-operations-go/detectors/gcp |
| `github.com/gorilla/securecookie` | `v1.1.2` | `BSD-3-Clause` | https://github.com/gorilla/securecookie |
| `github.com/gorilla/sessions` | `v1.4.0` | `BSD-3-Clause` | https://github.com/gorilla/sessions |
| `github.com/grpc-ecosystem/grpc-gateway/v2` | `v2.29.0` | `BSD-3-Clause` | https://github.com/grpc-ecosystem/grpc-gateway/v2 |
| `github.com/hashicorp/golang-lru/v2` | `v2.0.7` | `см. исходный пакет` | https://github.com/hashicorp/golang-lru/v2 |
| `github.com/josharian/intern` | `v1.0.0` | `MIT` | https://github.com/josharian/intern |
| `github.com/jpillora/backoff` | `v1.0.0` | `см. исходный пакет` | https://github.com/jpillora/backoff |
| `github.com/json-iterator/go` | `v1.1.12` | `см. исходный пакет` | https://github.com/json-iterator/go |
| `github.com/julienschmidt/httprouter` | `v1.3.0` | `см. исходный пакет` | https://github.com/julienschmidt/httprouter |
| `github.com/klauspost/compress` | `v1.19.1` | `см. исходный пакет` | https://github.com/klauspost/compress |
| `github.com/klauspost/cpuid/v2` | `v2.2.10` | `см. исходный пакет` | https://github.com/klauspost/cpuid/v2 |
| `github.com/kr/pretty` | `v0.3.1` | `см. исходный пакет` | https://github.com/kr/pretty |
| `github.com/kr/pty` | `v1.1.1` | `см. исходный пакет` | https://github.com/kr/pty |
| `github.com/kr/text` | `v0.2.0` | `см. исходный пакет` | https://github.com/kr/text |
| `github.com/KyleBanks/depth` | `v1.2.1` | `MIT` | https://github.com/KyleBanks/depth |
| `github.com/kylelemons/godebug` | `v1.1.0` | `см. исходный пакет` | https://github.com/kylelemons/godebug |
| `github.com/labstack/echo/v4` | `v4.15.1` | `MIT` | https://github.com/labstack/echo/v4 |
| `github.com/labstack/gommon` | `v0.4.2` | `MIT` | https://github.com/labstack/gommon |
| `github.com/lib/pq` | `v1.12.3` | `MIT` | https://github.com/lib/pq |
| `github.com/lufia/plan9stats` | `v0.0.0-20211012122336-39d0f177ccd0` | `см. исходный пакет` | https://github.com/lufia/plan9stats |
| `github.com/mailru/easyjson` | `v0.7.7` | `MIT` | https://github.com/mailru/easyjson |
| `github.com/mattn/go-colorable` | `v0.1.14` | `MIT` | https://github.com/mattn/go-colorable |
| `github.com/mattn/go-isatty` | `v0.0.20` | `MIT` | https://github.com/mattn/go-isatty |
| `github.com/modern-go/concurrent` | `v0.0.0-20180306012644-bacd9c7ef1dd` | `см. исходный пакет` | https://github.com/modern-go/concurrent |
| `github.com/modern-go/reflect2` | `v1.0.2` | `см. исходный пакет` | https://github.com/modern-go/reflect2 |
| `github.com/munnerz/goautoneg` | `v0.0.0-20191010083416-a7dc8b61c822` | `BSD-3-Clause` | https://github.com/munnerz/goautoneg |
| `github.com/mwitkow/go-conntrack` | `v0.0.0-20190716064945-2f068394615f` | `см. исходный пакет` | https://github.com/mwitkow/go-conntrack |
| `github.com/ncruces/go-strftime` | `v1.0.0` | `MIT` | https://github.com/ncruces/go-strftime |
| `github.com/niemeyer/pretty` | `v0.0.0-20200227124842-a10e7caefd8e` | `см. исходный пакет` | https://github.com/niemeyer/pretty |
| `github.com/pelletier/go-toml/v2` | `v2.2.4` | `MIT` | https://github.com/pelletier/go-toml/v2 |
| `github.com/phpdave11/gofpdi` | `v1.0.14-0.20211212211723-1f10f9844311` | `MIT` | https://github.com/phpdave11/gofpdi |
| `github.com/pkg/errors` | `v0.8.1` | `BSD-2-Clause` | https://github.com/pkg/errors |
| `github.com/planetscale/vtprotobuf` | `v0.6.1-0.20240319094008-0393e58bdf10` | `см. исходный пакет` | https://github.com/planetscale/vtprotobuf |
| `github.com/pmezard/go-difflib` | `v1.0.0` | `см. исходный пакет` | https://github.com/pmezard/go-difflib |
| `github.com/power-devops/perfstat` | `v0.0.0-20210106213030-5aafc221ea8c` | `см. исходный пакет` | https://github.com/power-devops/perfstat |
| `github.com/prometheus/client_golang` | `v1.24.1` | `Apache-2.0` | https://github.com/prometheus/client_golang |
| `github.com/prometheus/client_model` | `v0.6.2` | `Apache-2.0` | https://github.com/prometheus/client_model |
| `github.com/prometheus/common` | `v0.70.1` | `Apache-2.0` | https://github.com/prometheus/common |
| `github.com/prometheus/procfs` | `v0.21.1` | `Apache-2.0` | https://github.com/prometheus/procfs |
| `github.com/PuerkitoBio/purell` | `v1.1.1` | `см. исходный пакет` | https://github.com/PuerkitoBio/purell |
| `github.com/PuerkitoBio/urlesc` | `v0.0.0-20170810143723-de5bf2ad4578` | `см. исходный пакет` | https://github.com/PuerkitoBio/urlesc |
| `github.com/rabbitmq/amqp091-go` | `v1.15.0` | `BSD-2-Clause` | https://github.com/rabbitmq/amqp091-go |
| `github.com/redis/go-redis/v9` | `v9.22.0` | `BSD-2-Clause` | https://github.com/redis/go-redis/v9 |
| `github.com/remyoudompheng/bigfft` | `v0.0.0-20230129092748-24d4a6f8daec` | `BSD-3-Clause` | https://github.com/remyoudompheng/bigfft |
| `github.com/ricochet2200/go-disk-usage/du` | `v0.0.0-20210707232629-ac9918953285` | `см. исходный пакет` | https://github.com/ricochet2200/go-disk-usage/du |
| `github.com/rogpeppe/fastuuid` | `v1.2.0` | `см. исходный пакет` | https://github.com/rogpeppe/fastuuid |
| `github.com/rogpeppe/go-internal` | `v1.14.1` | `см. исходный пакет` | https://github.com/rogpeppe/go-internal |
| `github.com/russross/blackfriday/v2` | `v2.0.1` | `см. исходный пакет` | https://github.com/russross/blackfriday/v2 |
| `github.com/sagikazarmark/locafero` | `v0.11.0` | `MIT` | https://github.com/sagikazarmark/locafero |
| `github.com/shirou/gopsutil/v3` | `v3.24.5` | `BSD-3-Clause` | https://github.com/shirou/gopsutil/v3 |
| `github.com/shoenig/go-m1cpu` | `v0.1.6` | `см. исходный пакет` | https://github.com/shoenig/go-m1cpu |
| `github.com/shoenig/test` | `v0.6.4` | `см. исходный пакет` | https://github.com/shoenig/test |
| `github.com/shurcooL/sanitized_anchor_name` | `v1.0.0` | `см. исходный пакет` | https://github.com/shurcooL/sanitized_anchor_name |
| `github.com/signintech/gopdf` | `v0.28.0` | `MIT` | https://github.com/signintech/gopdf |
| `github.com/sourcegraph/conc` | `v0.3.1-0.20240121214520-5f936abd7ae8` | `MIT` | https://github.com/sourcegraph/conc |
| `github.com/spf13/afero` | `v1.15.0` | `Apache-2.0` | https://github.com/spf13/afero |
| `github.com/spf13/cast` | `v1.10.0` | `MIT` | https://github.com/spf13/cast |
| `github.com/spf13/pflag` | `v1.0.10` | `BSD-3-Clause` | https://github.com/spf13/pflag |
| `github.com/spf13/viper` | `v1.21.0` | `MIT` | https://github.com/spf13/viper |
| `github.com/spiffe/go-spiffe/v2` | `v2.7.0` | `см. исходный пакет` | https://github.com/spiffe/go-spiffe/v2 |
| `github.com/stretchr/objx` | `v0.5.0` | `см. исходный пакет` | https://github.com/stretchr/objx |
| `github.com/stretchr/testify` | `v1.11.1` | `см. исходный пакет` | https://github.com/stretchr/testify |
| `github.com/subosito/gotenv` | `v1.6.0` | `MIT` | https://github.com/subosito/gotenv |
| `github.com/swaggo/swag` | `v1.16.2` | `MIT` | https://github.com/swaggo/swag |
| `github.com/tklauser/go-sysconf` | `v0.3.12` | `BSD-3-Clause` | https://github.com/tklauser/go-sysconf |
| `github.com/tklauser/numcpus` | `v0.6.1` | `Apache-2.0` | https://github.com/tklauser/numcpus |
| `github.com/urfave/cli/v2` | `v2.3.0` | `см. исходный пакет` | https://github.com/urfave/cli/v2 |
| `github.com/valyala/bytebufferpool` | `v1.0.0` | `MIT` | https://github.com/valyala/bytebufferpool |
| `github.com/valyala/fasttemplate` | `v1.2.2` | `MIT` | https://github.com/valyala/fasttemplate |
| `github.com/xhit/go-str2duration/v2` | `v2.1.0` | `см. исходный пакет` | https://github.com/xhit/go-str2duration/v2 |
| `github.com/yuin/goldmark` | `v1.4.13` | `см. исходный пакет` | https://github.com/yuin/goldmark |
| `github.com/yuin/gopher-lua` | `v1.1.1` | `MIT` | https://github.com/yuin/gopher-lua |
| `github.com/yusufpapurcu/wmi` | `v1.2.4` | `MIT` | https://github.com/yusufpapurcu/wmi |
| `github.com/zeebo/xxh3` | `v1.1.0` | `см. исходный пакет` | https://github.com/zeebo/xxh3 |
| `go.opentelemetry.io/auto/sdk` | `v1.2.1` | `Apache-2.0` | https://go.opentelemetry.io/auto/sdk |
| `go.opentelemetry.io/contrib/detectors/gcp` | `v1.44.0` | `см. исходный пакет` | https://go.opentelemetry.io/contrib/detectors/gcp |
| `go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp` | `v0.61.0` | `см. исходный пакет` | https://go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp |
| `go.opentelemetry.io/otel` | `v1.45.0` | `Apache-2.0` | https://go.opentelemetry.io/otel |
| `go.opentelemetry.io/otel/exporters/otlp/otlptrace` | `v1.45.0` | `Apache-2.0` | https://go.opentelemetry.io/otel/exporters/otlp/otlptrace |
| `go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc` | `v1.45.0` | `Apache-2.0` | https://go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc |
| `go.opentelemetry.io/otel/metric` | `v1.45.0` | `Apache-2.0` | https://go.opentelemetry.io/otel/metric |
| `go.opentelemetry.io/otel/sdk` | `v1.45.0` | `Apache-2.0` | https://go.opentelemetry.io/otel/sdk |
| `go.opentelemetry.io/otel/sdk/metric` | `v1.45.0` | `см. исходный пакет` | https://go.opentelemetry.io/otel/sdk/metric |
| `go.opentelemetry.io/otel/trace` | `v1.45.0` | `Apache-2.0` | https://go.opentelemetry.io/otel/trace |
| `go.opentelemetry.io/proto/otlp` | `v1.11.0` | `Apache-2.0` | https://go.opentelemetry.io/proto/otlp |
| `go.uber.org/atomic` | `v1.11.0` | `MIT` | https://go.uber.org/atomic |
| `go.uber.org/goleak` | `v1.3.0` | `см. исходный пакет` | https://go.uber.org/goleak |
| `go.yaml.in/yaml/v2` | `v2.4.4` | `см. исходный пакет` | https://go.yaml.in/yaml/v2 |
| `go.yaml.in/yaml/v3` | `v3.0.4` | `Apache-2.0` | https://go.yaml.in/yaml/v3 |
| `golang.org/x/crypto` | `v0.54.0` | `BSD-3-Clause` | https://golang.org/x/crypto |
| `golang.org/x/exp` | `v0.0.0-20251023183803-a4bb9ffd2546` | `BSD-3-Clause` | https://golang.org/x/exp |
| `golang.org/x/mod` | `v0.37.0` | `см. исходный пакет` | https://golang.org/x/mod |
| `golang.org/x/net` | `v0.57.0` | `BSD-3-Clause` | https://golang.org/x/net |
| `golang.org/x/oauth2` | `v0.36.0` | `см. исходный пакет` | https://golang.org/x/oauth2 |
| `golang.org/x/sync` | `v0.22.0` | `см. исходный пакет` | https://golang.org/x/sync |
| `golang.org/x/sys` | `v0.47.0` | `BSD-3-Clause` | https://golang.org/x/sys |
| `golang.org/x/telemetry` | `v0.0.0-20260625142307-59b4966ccb57` | `см. исходный пакет` | https://golang.org/x/telemetry |
| `golang.org/x/term` | `v0.45.0` | `см. исходный пакет` | https://golang.org/x/term |
| `golang.org/x/text` | `v0.40.0` | `BSD-3-Clause` | https://golang.org/x/text |
| `golang.org/x/time` | `v0.14.0` | `BSD-3-Clause` | https://golang.org/x/time |
| `golang.org/x/tools` | `v0.47.0` | `BSD-3-Clause` | https://golang.org/x/tools |
| `golang.org/x/tools/go/expect` | `v0.1.1-deprecated` | `см. исходный пакет` | https://golang.org/x/tools/go/expect |
| `golang.org/x/tools/go/packages/packagestest` | `v0.1.1-deprecated` | `см. исходный пакет` | https://golang.org/x/tools/go/packages/packagestest |
| `golang.org/x/xerrors` | `v0.0.0-20191204190536-9bdfabe68543` | `см. исходный пакет` | https://golang.org/x/xerrors |
| `gonum.org/v1/gonum` | `v0.17.0` | `см. исходный пакет` | https://gonum.org/v1/gonum |
| `google.golang.org/genproto/googleapis/api` | `v0.0.0-20260803160001-6ac0973c030d` | `Apache-2.0` | https://google.golang.org/genproto/googleapis/api |
| `google.golang.org/genproto/googleapis/rpc` | `v0.0.0-20260803160001-6ac0973c030d` | `Apache-2.0` | https://google.golang.org/genproto/googleapis/rpc |
| `google.golang.org/grpc` | `v1.83.0` | `Apache-2.0` | https://google.golang.org/grpc |
| `google.golang.org/protobuf` | `v1.36.11` | `BSD-3-Clause` | https://google.golang.org/protobuf |
| `gopkg.in/check.v1` | `v1.0.0-20201130134442-10cb98267c6c` | `см. исходный пакет` | https://gopkg.in/check.v1 |
| `gopkg.in/natefinch/lumberjack.v2` | `v2.2.1` | `MIT` | https://gopkg.in/natefinch/lumberjack.v2 |
| `gopkg.in/yaml.v2` | `v2.4.0` | `см. исходный пакет` | https://gopkg.in/yaml.v2 |
| `gopkg.in/yaml.v3` | `v3.0.1` | `Apache-2.0` | https://gopkg.in/yaml.v3 |
| `modernc.org/cc/v4` | `v4.27.1` | `см. исходный пакет` | https://modernc.org/cc/v4 |
| `modernc.org/ccgo/v4` | `v4.30.1` | `см. исходный пакет` | https://modernc.org/ccgo/v4 |
| `modernc.org/fileutil` | `v1.3.40` | `см. исходный пакет` | https://modernc.org/fileutil |
| `modernc.org/gc/v2` | `v2.6.5` | `см. исходный пакет` | https://modernc.org/gc/v2 |
| `modernc.org/gc/v3` | `v3.1.1` | `см. исходный пакет` | https://modernc.org/gc/v3 |
| `modernc.org/goabi0` | `v0.2.0` | `см. исходный пакет` | https://modernc.org/goabi0 |
| `modernc.org/libc` | `v1.67.6` | `BSD-3-Clause / MIT` | https://modernc.org/libc |
| `modernc.org/mathutil` | `v1.7.1` | `BSD-3-Clause` | https://modernc.org/mathutil |
| `modernc.org/memory` | `v1.11.0` | `BSD-3-Clause` | https://modernc.org/memory |
| `modernc.org/opt` | `v0.1.4` | `см. исходный пакет` | https://modernc.org/opt |
| `modernc.org/sortutil` | `v1.2.1` | `см. исходный пакет` | https://modernc.org/sortutil |
| `modernc.org/sqlite` | `v1.46.1` | `BSD-3-Clause` | https://modernc.org/sqlite |
| `modernc.org/strutil` | `v1.2.1` | `см. исходный пакет` | https://modernc.org/strutil |
| `modernc.org/token` | `v1.1.0` | `см. исходный пакет` | https://modernc.org/token |
| `sigs.k8s.io/yaml` | `v1.3.0` | `см. исходный пакет` | https://sigs.k8s.io/yaml |

## Примечание

Этот файл сгенерирован из метаданных зависимостей. Он не заменяет полные тексты лицензий и юридическую проверку; при распространении бинарников соблюдайте условия каждой лицензии. Если компонент помечен «см. исходный пакет», его лицензия не была определена автоматически — проверьте исходный пакет.

*Сгенерировано: 2026-12-08*
