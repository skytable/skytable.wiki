## Introduction
Skytable is written in C and Rust, together requiring several build tools and dependencies. Also, our CI test suite is limited to a number of runner platforms (inclusive of OSes and/or architectures). This situation demands us to define an official "support level" or "tiering" for these platforms.

## Support levels (tiers)
|  |Tier 1 (T1)<br>(full support) |Tier 2 (T2)<br>(known to build but not shipped)|Tier 3 (T3)<br>(untested)|Tier 4 (T4)<br>(unsupported)|
|--|-----------|------------|------|------|
|Known to compile on this platform|✔️|✔️|✔️|❌|
|The entire test suite has been successfully run on this platform|✔️|✔️|❌|❌|
|The test-suite is run on every commit by our CI|✔️|❌|❌|❌|
|Native binaries are shipped by us|✔️|❌|❌|❌|
|Build tools are natively shipped for this platform in a similar support-level|✔️|❌|❌|❌|
|**Architectures**|- GNU/Linux (aarch64/x86_64/i686)<br>- macOS (x86_64)<br>- Windows (x86_64/i686)|- macOS (arm64v8) [[see #127](https://github.com/skytable/skytable/issues/127)]<br>- Linux MUSL (x86_64) [[see #136](https://github.com/skytable/skytable/issues/136)]|&mdash;|&mdash;|

>⚠️**This list may be outdated; if it is, [please open an issue](https://github.com/skytable/skytable/issues/new/choose); thank you!**