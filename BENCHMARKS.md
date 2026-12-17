# Historical internal benchmarks

Windows reference machine: AMD Radeon RX 9060 XT 16 GB, Intel Core i9-11900K, 64 GB RAM. Internal archived results for Cycle 3 with LoRA and the V8 Vulkan engine. The run log and final profile selection use different configuration labels; these figures are historical observations, not proof that every packaged profile reproduces them.

| Metric | Recorded value |
|---|---:|
| Internal score | 854 / 1,000 |
| Programming, static grading | 190 / 200 |
| Median E2E throughput | 44.05 tokens/s |
| Median decode throughput | 47.74 tokens/s |
| P90 decode throughput | 49.83 tokens/s |
| Median time to first token | 254 ms |
| Dedicated VRAM median in benchmark archive | 14.88 GiB |
| V8 configured context / longest validated prompt in six-case internal check | 32,768 / 30,168 tokens |
| Endurance duration / requests / generated tokens | 7,208.50 s / 1,964 / 575,627 |
| Endurance technical errors / planned restarts | 0 / 2 |

Throughput metrics summarize three 100-item runs. No executable-programming validation is claimed. Full raw reports, prompts and a public reproduction kit are not included. No claim of superiority over stock Gemma and no projection to other hardware or VecKtor OS.

