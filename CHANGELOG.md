# Changelog

All notable changes to `xdge` will be documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2025-03-31

### Added
- Full implementation of XDG Base Directory Specification v0.8
- `XdgDirs::new()` and `XdgDirs::try_new()` constructors
- `XdgDirs::new_with_home()` for test injection
- Path accessors: `data_home`, `config_home`, `state_home`, `cache_home`, `user_bin_dir`
- `runtime_dir()` returning `Result<Option<PathBuf>>` with spec-compliant handling
- `runtime_dir_or_fallback()` with automatic stderr warning when `$XDG_RUNTIME_DIR` unset
- Multi-directory accessors: `data_dirs`, `config_dirs`, `data_search_dirs`, `config_search_dirs`
- File-finding helpers: `find_data_file`, `find_config_file`, `find_all_data_files`, `find_all_config_files`
- Directory-creation helpers: `create_{data,config,state,cache,runtime}_{home,subdir}` — all use mode `0700`
- File-placement helpers: `place_{data,config,state,cache,runtime}_file` — create parent dirs automatically
- Silent rejection of relative paths in all XDG environment variables (spec §3)
- Zero dependencies in production code
- Full doc-comment coverage with runnable examples
- 21 unit tests + 6 doc-tests
