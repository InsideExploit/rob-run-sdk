# rob-run-sdk

IL2CPP SDK of ROB RUN (Unity 6000.3.29f1 since build 27093471, 6000.3.18f1 before), dumped from the game with [Il2CppDumper](https://github.com/Perfare/Il2CppDumper).

Each folder is one Steam build:

| Build | Folder |
| --- | --- |
| 27672270 (25 December 2026) | [`27672270`](27672270) |
| 27650318 (24 December 2026) | [`27650318`](27650318) |
| 27598886 (22 December 2026) | [`27598886`](27598886) |
| 27503816 (18 December 2026) | [`27503816`](27503816) |
| 27322087 (11 December 2026) | [`27322087`](27322087) |
| 27283535 (10 December 2026) | [`27283535`](27283535) |
| 27148287 (4 December 2026) | [`27148287`](27148287) |
| 27096853 (2 December 2026) | [`27096853`](27096853) |
| 27093471 (2 December 2026) | [`27093471`](27093471) |
| 27059819 (1 December 2026) | [`27059819`](27059819) |
| 26866884 (23 November 2026) | [`26866884`](26866884) |
| 26807668 (20 November 2026) | [`26807668`](26807668) |
| 26726105 (17 November 2026) | [`26726105`](26726105) |
| 26615022 (12 November 2026) | [`26615022`](26615022) |
| 26599424 (11 November 2026) | [`26599424`](26599424) |
| 26586703 (11 November 2026) | [`26586703`](26586703) |
| 26559853 (10 November 2026) | [`26559853`](26559853) |
| 26509119 (8 November 2026) | [`26509119`](26509119) |

| File | Contents |
| --- | --- |
| `dump.cs` | Every type with its fields, field offsets, properties and methods. Methods carry their RVA, offset and VA. |
| `script.zip` | `script.json` (zipped, it is over GitHub's 100 MB limit): method addresses, string literals and metadata usages for the IDA and Ghidra scripts. |
| `stringliteral.json` | String literals with their addresses. |
| `DummyDll/` | Dummy assemblies with the type metadata and no method bodies. Open them in dnSpy or ILSpy, or reference them from a project. |
