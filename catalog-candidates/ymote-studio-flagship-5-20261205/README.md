# OctoSense Studio Flagship 5 (v0.1.0) Catalog Candidate

Prepared for [submission #237](https://github.com/OctoSense-org/OctoSense-App-Hub/issues/237).
Admits 5 professional-grade Splash apps (Travel, Wellness, Weather, Paris Guide, Tech News)
at sequence 17 on authenticated public sequence 16, retaining all 16 historical entries unchanged.

## Verified Releases

| App | App ID | Repository | Run | Pack SHA-256 | Bundle BLAKE3 |
| --- | --- | --- | --- | --- | --- |
| **WanderAtlas** | `io.github.ymote.wanderatlas` | https://github.com/ymote/octosense-wanderatlas (`v0.1.0` @ `2974acab65`) | [47490998123](https://github.com/ymote/octosense-wanderatlas/actions/runs/47490998123) | `2930a004e9f3fcdddcfa06849242ebbf213644f42fd802113aba2f8d473db2ab` | `e1496d332aea74b906f053ed60f3cad6f5452af15f3225a1b19a0d979e3d2878` |
| **AuraFlow** | `io.github.ymote.auraflow` | https://github.com/ymote/octosense-auraflow (`v0.1.0` @ `75c1636589`) | [47491010364](https://github.com/ymote/octosense-auraflow/actions/runs/47491010364) | `6bc0e15ccad8ddcd02f4c5c12651e756baf45eea59cae67bac546b162d50c0ac` | `3568ba727f5b85e67c7148720d37b87859e2aea7f618da21cfb94fde9dd86a1e` |
| **SkyPulse** | `io.github.ymote.skypulse` | https://github.com/ymote/octosense-skypulse (`v0.1.0` @ `dbe10995fe`) | [47491023218](https://github.com/ymote/octosense-skypulse/actions/runs/47491023218) | `a2c1265d2c1eb356a1664279bffcc70db65034f81391d00efbbd6b8012419b65` | `1d4789937afbebc3583c68fd1efe6529856c77117a3634737aaf16e88c844ef9` |
| **Paris Lumière** | `io.github.ymote.parislumiere` | https://github.com/ymote/octosense-parislumiere (`v0.1.0` @ `39fecb507d`) | [47491035962](https://github.com/ymote/octosense-parislumiere/actions/runs/47491035962) | `6fbc4f3421f5ee0afb9232a14a442c5b13a1bc09cce838c8a7e6234a1c930db9` | `08bf71d5121a1a2766e9c908999d155c1ff01f312a654c2574cc47de16c01d85` |
| **PulseWire** | `io.github.ymote.pulsewire` | https://github.com/ymote/octosense-pulsewire (`v0.1.0` @ `6399d62752`) | [47491051431](https://github.com/ymote/octosense-pulsewire/actions/runs/47491051431) | `23eae833c10c02df58bb36ab0a95cbe223ce0df17ea3173f8d7242d062698c98` | `735a033b13fd96c7983bf645fc39c13262d4520798a82a93e630f465c030e6fe` |

## Reviewed Transaction

- Base sequence: `16` (`5f1ae71e0b3ef87536be5af2f6a1c0e2c79501907a232fc23e9d9d318bc05c52`)
- Proposed sequence: `17` (`2026-12-05`)
- Prepared payload SHA-256: `385234e6a6bf5ea8ab74d7f114d4b41da487a58c99f0298e0a6edee73fb9f69d`

Every release pack passed `hub publisher-unpack`, `hub publisher-verify --catalog catalog-v2.json`,
`hub check --catalog catalog-v2.json`, live `card-host` execution across primary and secondary views,
and `hub catalog-prepare` with zero findings.
