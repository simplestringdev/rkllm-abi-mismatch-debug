# Chasing a segfault-then-silent-failure chain in an RK3588 NPU LLM stack: kernel DTB, then 4 C-struct ABI mismatches, then a logic bug that silently ate every response

## Summary

Getting local LLM inference working on a Rockchip RK3588 NPU (6 TOPS INT8, via the
vendor `librkllmrt.so` runtime + a third-party Python wrapper around it) turned into a
chain of four independent, stacked bugs — each one only becoming visible once the
previous one was fixed. In order: (1) an outdated NPU kernel driver, (2) a stale
devicetree blob that never actually shipped with the new kernel package, causing a
silent `deferred probe pending` and a null-pointer segfault two layers away, (3) four
separate C-struct ABI mismatches between the Python wrapper's ctypes definitions and
the actual native library version in use, and (4) a one-line logic bug that made every
single generation call return empty text while still reporting success. None of the
four had anything to do with the "obvious" first symptom.

## Environment

- SoC: Rockchip RK3588, 6-core big.LITTLE (4×Cortex-A76 + 4×Cortex-A55), 6 TOPS NPU
- Kernel: custom-built `linux-rockchip` tracking an OrangePi vendor branch
- NPU runtime: vendor closed-source `librkllmrt.so`, version 1.1.4
- Wrapper: a third-party Python/ctypes project exposing an Ollama-compatible HTTP API
  over the native runtime, running in a container
- Models: `.rkllm`-format quantized weights (W8A8) matching the runtime version

## Bug 1 — NPU kernel driver out of date

The stock driver shipped with the SBC's vendor kernel was several versions behind what
the runtime expected. Rebuilding the kernel with a newer `rknpu` driver from an
upstream vendor branch resolved the initial load error, but — because the branch was
tracked at HEAD rather than pinned to a stable tag — it silently introduced bug 2.

## Bug 2 — Stale devicetree blob shadowing the correct one

**Symptom:** the native runtime crashed with a `SIGSEGV` inside its own initialization
call, with the crash backtrace bottoming out in `strlen()` on what looked like a null
pointer — nothing in the Python layer, nothing in the model file.

**Root cause:** the new kernel *package* correctly installed an updated devicetree
blob to a version-qualified path, but the bootloader on this board loads devicetree
blobs from a generic, unversioned path that the packaging never touched. The **old**
`.dtb` was still what actually booted. That old blob was missing a `clocks` property on
the memory-controller (`dfi`) node — a property only added upstream after the blob had
last been refreshed. Missing it left the DMC (DRAM frequency scaling) driver stuck
permanently in `deferred probe pending`, which in turn left an NPU-adjacent kernel
interface in a state the closed-source userspace runtime did not defensively check for
before dereferencing it — hence the segfault two abstraction layers away from the
actual defect.

**Fix:** copy the devicetree blob actually shipped by the installed kernel package into
the generic path the bootloader reads, so the two stop disagreeing. `dmesg` afterward
showed the DMC driver probing and attaching normally.

**Lesson:** "the new kernel is installed" and "the new kernel is what's actually
booting, in full" are not the same claim on boards where the bootloader's devicetree
search path doesn't match where the package manager unpacks the current kernel's DTBs.
A segfault deep inside a closed-source library, with no useful backtrace into your own
code, can have a root cause in a completely different subsystem (here: clock/memory
controller probing) that happens to leave a shared kernel interface in a state the
library's error handling doesn't expect.

## Bug 3 — Four C-struct ABI mismatches between wrapper and native runtime

**Symptom:** same outward crash signature as bug 2 (segfault around model
initialization), but persisting after the DTB fix — a coincidence of symptom, not
cause, that briefly caused the investigation to re-chase bug 2's territory before
realizing the two were unrelated.

**Root cause:** the native library actually deployed was version **1.1.4** (matching
the downloaded model files), but the wrapper's Python source — tracking that project's
main branch — had moved on to target a later ABI, version **1.3.0**. Several of the
C structs passed across the ctypes boundary had changed shape between those versions:
fields added, removed, retyped, or reordered. Passing a 1.3.0-shaped struct into a
1.1.4 library reads/writes the wrong bytes at the wrong offsets — which manifests as
"random" crashes or corruption, not a clean error.

**Method:** rather than guess field-by-field, the official native header for the
*exact* runtime version in use (fetched from the vendor's tagged release, not HEAD) was
diffed field-by-field against the wrapper's Python struct definitions. Where behavior
was still ambiguous, `gdb` was attached at the native entry point (breakpoint on the
`init` call), and the raw memory backing the struct was inspected (`x/N x $reg`) and
compared byte-for-byte against the expected layout from the official header.

**The four mismatches found and fixed** (illustrative, exact field names vendor- and
version-specific):

1. A numeric parameter typed `float` in the wrapper that the target version defines as
   `int32`, plus wrapper-only fields that don't exist in this version's struct and are
   silently reading/writing into what the library treats as padding or an adjacent
   field.
2. An "extended parameters" struct where the wrapper defined several **named** fields
   that don't exist at all in the deployed version — which in that version is just one
   small named field followed by a large reserved/padding block. Writing named data
   into what the library treats as reserved bytes corrupts unrelated runtime state.
3. A callback registration mismatch: the deployed version's init function expects a
   single simple function pointer as its callback argument; the wrapper (targeting the
   later ABI) was constructing and passing a whole callback-registration **struct**
   instead — the wrong argument shape entirely, not just a wrong field inside a
   correct argument.
4. An input/result struct with extra trailing fields (present in later versions, not in
   this one) that the library never writes to. Downstream code that read those fields
   after a call was reading uninitialized/garbage memory, which is what produced a
   `NULL pointer access` several calls later, in a different function, over what turned
   out to be leftover stack/heap garbage rather than a null pointer at all.

**Fix:** each struct definition in the wrapper was corrected to exactly match the
official header for the deployed runtime version, field types, order, and padding
included. A related, smaller compatibility fix was needed in the request-handling code,
which assumed a newer call shape (`(tokens, cache_file)` tuple) than the version of the
codebase actually running.

**Lesson:** when a Python (or any FFI) wrapper is developed against a library's `main`/
`HEAD` branch, but a production deployment pins an older tagged release of the native
`.so` for compatibility with existing model artifacts, the wrapper's ABI and the
library's actual ABI can silently diverge with zero compile-time or load-time errors —
ctypes doesn't check any of this. Diffing the wrapper's struct definitions against the
*exact* version's official header, not the latest one, is the only reliable check.

## Bug 4 — Every generation call succeeded and returned nothing

**Symptom:** after fixing bug 3, model load succeeded and inference calls returned
`success` in well under a second — but with an empty response body, every time,
regardless of prompt.

**Investigation:** the first hypothesis (an async/polling race between the native
callback and the Python-side worker loop) was disproven with instrumented timestamps:
the native callback fired synchronously, inside the same call that invoked inference,
before that call even returned. The polling loop was correct and irrelevant.

**Root cause:** the wrapper's `run()` method unconditionally force-appended an
end-of-sequence token to the input token list before handing it to the native runtime,
whenever the input didn't already end in one:

```python
if token_input and token_input[-1] != 2:
    token_input.append(2)
```

On this runtime version, if the input context *already* ends in an EOS token, the
native engine interprets that as "generation is already complete" and immediately
fires the completion callback with a "finished" state — **without ever entering its
normal token-generation state**. So every call "succeeded," in well under the time it
would take to generate even one token, having generated zero.

**Fix:** delete the forced-EOS-append entirely; pass the tokenizer's output to the
native runtime unmodified.

**Lesson:** a fast, successful-looking response is not evidence that the expected code
path ran — here, "success in 10ms" was itself the anomaly (real generation took
hundreds of milliseconds to seconds), and treating unexpectedly-good latency as
suspicious rather than lucky is what should have shortened this investigation. Also:
defensive code copied from elsewhere ("make sure the sequence ends in EOS") can be
actively wrong when the thing being defended against — a caller that doesn't already
terminate its input properly — was never actually happening, and the "fix" instead
triggers a legitimate but unwanted engine short-circuit path.

## Overall takeaways

- Four bugs, four different layers (bootloader/devicetree, kernel driver state,
  FFI struct ABI, application logic), three of which produced the *same* outward
  symptom (a segfault or null-pointer-shaped crash near model init). Symptom-matching
  across layers is a trap; each was root-caused independently by going one level
  deeper than the previous fix, not by pattern-matching to "we saw this crash before."
- For any closed-source native library exposed over ctypes/FFI: pin the wrapper's
  struct definitions to the *exact* version of the header matching the deployed
  `.so`, not the wrapper project's current `main` branch — and re-verify after any
  library or wrapper upgrade, since nothing in the toolchain will catch a mismatch
  for you.
- "It returned success, fast" is a data point to be suspicious of, not reassured by,
  when the operation is normally slow.
