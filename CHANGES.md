# Changes made on 2026-12-01 (after the submitted zip)

Everything below is small and additive. No part of the lexer, grammar,
semantic checks, IR generator or runtime was rewritten.

1. **examples/10_insertion_sort.rhy** (new): insertion sort written in RHYTHM.
   The sort runs inside a track, so each shift plays a short note and each
   key landing in place plays a longer one. Required by the course brief
   (Merge Sort or Insertion Sort); the old submission only had bubble sort.
2. **examples/11_merge_sort.rhy** (new): recursive top-down merge sort with a
   helper list. Each merged run is played back; deeper recursion is quieter.
3. **rhythmc** gained two flags (about 20 lines of shell):
   * `--jit` runs the generated LLVM IR straight away with `lli` (LLVM's JIT),
     linking the same runtime archive. So the project now does both AOT and JIT.
   * `--opt` also writes `name.opt.ll`, the IR after `opt -O2`, and prints the
     line count before and after, to show LLVM optimising our IR.
4. **tests/run_tests.sh**: every example now also runs through the JIT, and its
   printed output and WAV files must match the interpreter byte for byte.
   Result: 70 passed, 0 failed.
5. **Makefile**: `make` now runs `chmod +x rhythmc tests/run_tests.sh`. The zip had
   lost the executable bit, so `make test` failed with "Permission denied" on a
   fresh unzip.
6. **README.md**: documents JIT, `--opt`, and the two new examples.
   (README.pdf was not regenerated.)
7. **rhythmc --play** (about 20 lines of shell): runs the program (JIT or
   compiled), then plays every .wav it just wrote in the current folder through
   the Windows speakers, using `powershell.exe` and `Media.SoundPlayer` from WSL.
8. **Makefile demo targets**: `make hello`, `arpeggio`, `twinkle`, `fib`, `bubble`,
   `euclid`, `primes`, `walk`, `insertion`, `merge`. Each is one line that runs
   `./rhythmc --play --jit` on that example. Tests unchanged: 70 passed, 0 failed.
9. **make play F=file.rhy** runs and plays any program (default `my_song.rhy`).
   **my_song.rhy** (new, in the project root so the test suite ignores it) is a
   commented starter to edit live.
10. **New instruments `piano` and `pluck`** (engine.c, rhythm.l): a note plus
    softer overtones, multiplied by an envelope that fades the note out, slowly
    for piano and quickly for pluck. `piano` and `pluck` are now keywords.
11. **New instrument `drums`**: low notes play a kick (sine with falling pitch),
    middle notes a snare (noise plus a tone), high notes a hi-hat (short noise).
    The noise is computed from the sample position, so it is identical in the
    interpreter, AOT and JIT.
12. **New statement `echo N;`** (0 to 100, inside a track): adds three quieter
    repeats 0.3 seconds apart. Checked at compile time like `volume`.
    New test `tests/programs/drums_echo.rhy`. Result: 71 passed, 0 failed.
