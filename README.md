# Hi, I'm Cüneyt 👋

[Türkçesi için tıklayın](https://github.com/cuneytinan/cuneytinan/blob/main/README.tr.md)

I make programs smaller and/or faster.

Kolmogorov complexity and Shannon entropy are my two obsessions. What is the shortest program that still does the job? How few bits does the data really need? That is one axis: size. The other is speed and memory: the fewest CPU cycles, the fewest bytes of RAM, bitwise operations instead of branches, no wasted allocations. The two often pull against each other, and finding the balance is the fun part.

CPUs, RAM and disks I can reason about. GPUs are another dimension, and there my friends Claude & Gemini show me the way 😄

I studied Molecular Biology and Genetics at Gebze Technical University, so lately I point all of this at genomes.

## ♟️ [FideLite](https://github.com/cuneytinan/FideLite): how small can chess get if it stays chess?

Kolmogorov complexity, chased as far as it goes in a simulation. Not one rule skipped, faithful to FIDE, in every language I can reach.

| | Size | |
|---|---|---|
| **[FideLite](https://github.com/cuneytinan/FideLite)** | **1,527 bytes** | JavaScript, the full FIDE arbiter |
| **[chessinbytes](https://github.com/cuneytinan/chessinbytes)** | **911 bytes** | HTML, click and play |
| **[FullChess-512](https://github.com/cuneytinan/FullChess-512)** | **434 bytes** | x86 assembly, boots without an operating system |
| **[Rust-Chess](https://github.com/cuneytinan/Rust-Chess)** | **1,797 bytes** | Rust |

There are dozens of variants. **[fidelite.art](https://www.fidelite.art)** is the roof over all of them, and more than that: it takes the rules apart [article by article](https://www.fidelite.art/#rules) to show what each one means for a chess program, and lists [what every platform should have](https://www.fidelite.art/#wishlist). More than playing chess, understanding its world is a passion of mine.

## ⚖️ [Mateless](https://github.com/cuneytinan/Mateless): the fairest result, down to the last edge case

Platforms and arbiter apps skip some rules and take shortcuts on others. Mateless goes back over all of them, down to the rarest edge cases, and decides win, loss or draw in the fairest way.

My claim: the most modern and most accurate arbiter algorithm there is, in 23 languages. Some of the ports are still in progress and will be finished within a few months; the details are in the repo. So is the data, so test it.

It thinks in bitboards, the fastest method in chess programming, right up against the limit of the processor. I can't claim it is the absolute limit, but it is certainly very close. If you know how to make it faster, write to me.

## 🧬 [VisionC](https://github.com/cuneytinan/VisionC): genome compression in one C file

No dependencies, no floating point. Six levels, every one of them among the best in speed, ratio and memory. With a small neural network on top, it stores the complete human genome in **[522,075,864 bytes](https://github.com/cuneytinan/VisionC/tree/HEAD/rekor)**. All measurements are in the repo.

## 🦀 Where I've contributed

- **Rust compiler**: five merged performance PRs: [#166978](https://github.com/rust-lang/rust/pull/166978), [#167029](https://github.com/rust-lang/rust/pull/167029), [#167242](https://github.com/rust-lang/rust/pull/167242), [#167313](https://github.com/rust-lang/rust/pull/167313), [#167470](https://github.com/rust-lang/rust/pull/167470)
- **[chasolver](https://github.com/miguel-ambrona/chasolver)**: three merged fixes

## How I got here

At 12 I was building Counter-Strike 1.6 maps. Compiling one took hours, and when it failed, nothing on the screen told you why. That is where I learned to debug. Years later, chess code golf became my lesson in Kolmogorov complexity: how far can you simplify an algorithm while it still does the same thing? The same question turned out to work on compilers and genomes.

## Now

I'm a recent graduate (2025) looking for a junior role in bioinformatics or performance engineering, ideally where biology meets LLMs.

[LinkedIn](https://www.linkedin.com/in/cuneytinan)
