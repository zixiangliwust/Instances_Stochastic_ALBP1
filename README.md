# Instances_Stochastic_ALBP1

## 1. Instances for the stochastic assembly line balancing problem to minimize the station number

This project contains the stochastic assembly line balancing instances stored in the `Instances` folder and generated as described in [1]. In the chance-constrained stochastic ALBP-1, task times are normally distributed with known means and variances, and the cycle-time constraint must be satisfied with a prescribed probability.

The mean task times are the original deterministic task times. Following [1], the task variances are randomly generated as follows:

- Low variance: \(U[0,(t_i/4)^2]\)
- High variance: \(U[0,(t_i/2)^2]\)

Three chance-constraint levels are used: \(\alpha\in\{0.90,0.95,0.975\}\), with corresponding \(z_\alpha\) values of 1.280, 1.645, and 1.960. Each base instance has six generated files:

| File suffix | Variance level | \(\alpha\) | \(z_\alpha\) |
|---|---|---:|---:|
| `_0` | Low | 0.90 | 1.280 |
| `_1` | Low | 0.95 | 1.645 |
| `_2` | Low | 0.975 | 1.960 |
| `_3` | High | 0.90 | 1.280 |
| `_4` | High | 0.95 | 1.645 |
| `_5` | High | 0.975 | 1.960 |

The repository contains 14,214 `.txt` instance files in total:

- Scholl-derived instances: \(269\times2\times3=1{,}614\) files [2].
- Otto-derived instances: \(525\times4\times2\times3=12{,}600\) files, covering the Otto-20, Otto-50, Otto-100, and Otto-1000 sets [3].

The precedence relations and original task-time data are taken from the corresponding Scholl [2] and Otto [3] benchmark sets. To gain a more in-depth and thorough understanding of this problem, interested authors are encouraged to refer to our relevant paper [1].

## References

[1] Zixiang Li, Celso Gustavo Stall Sikora, Ibrahim Kucukkoc. Chance-constrained stochastic assembly line balancing with branch, bound and remember algorithm. *Annals of Operations Research*, 2024, 335: 491–516.

[2] Armin Scholl, Robert Klein. SALOME: A bidirectional branch-and-bound procedure for assembly line balancing. *INFORMS Journal on Computing*, 1997, 9(4): 319–334.

[3] Alena Otto, Christian Otto, Armin Scholl. Systematic data generation and test design for solution algorithms on the example of SALBPGen for assembly line balancing. *European Journal of Operational Research*, 2013, 228(1): 33–45.

The other instances for the assembly/disassembly line balancing problem in papers by our team are now accessible on GitHub. Interested researchers can retrieve them from [https://github.com/zixiangliwust?tab=repositories](https://github.com/zixiangliwust?tab=repositories).

---

## Document Index

- [Descriptions of instance set (DOCX)](Descriptions%20of%20instance%20set.docx) — original instance-set description
- [CHANGELOG.md](CHANGELOG.md) — version history and changelog
- [VERSION](VERSION) — current version
- [LICENSE](LICENSE) — license

**Maintainer:** IISO Team ｜ **Version:** 1.2.1 ｜ **Last Updated:** 2026-12-26
