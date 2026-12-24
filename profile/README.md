![Ordinith — The order of execution.](https://raw.githubusercontent.com/ordinith/.github/main/profile/banner.svg)

## What should a computer forget between jobs?

A test suite starts a fresh process for every test. Starting once and reusing that process could save time. Then a test passes only when another test runs first.

At Ordinith, we study how operating systems schedule work, manage memory and keep jobs apart.

**What can we safely reuse?** Try leaving a file open in one job and checking whether the next can read it. If that file crosses a boundary it should never cross, the faster run fails the experiment.

---

[Materith](https://github.com/materith) studies the physical limits of the machine. [cr8ops](https://github.com/cr8ops) builds tools for checking software changes.
