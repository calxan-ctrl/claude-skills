---
name: optimize-hotspots
description: Use when the user asks to optimize, speed up, or cut memory, disk, load time, frame time or CI time in a script, app or game. Profiles first, ranks bottlenecks, then fixes and proves each one.
---

# Optimize hotspots

Measure first. Fix the largest cost first. Prove each fix with numbers. Do not guess.

## 1. Set the baseline

1. Find the command or action that is slow. If it is not clear, ask one question.
2. Choose one metric: time, memory, disk writes, frame time or CI minutes.
3. Run the same workload at least 3 times. Record each run and the median.
4. Record the machine, the input data and the commit.
5. Run the tests. Record failures that exist before you change anything.

If you cannot run the workload here (for example, a game that needs a GPU or the editor), say so. Give the user the exact profiler steps and ask for the capture. Do not invent numbers.

## 2. Profile

Use a flame graph where the tool supports it. Width shows the share of time or memory. Depth shows the call stack. A wide, flat top is a likely bottleneck.

| Target | Tools |
| --- | --- |
| Python | py-spy, cProfile; memray for memory |
| Node or web | node --cpu-prof, 0x; browser performance panel and bundle analyzer |
| s&box, Unity, Godot or other engine | The engine's own profiler: CPU, GPU, memory and garbage collection |
| Docker or Linux server | docker stats, perf, iotop; query plans for databases |
| CI | Step durations, cache hits, and jobs that run when they are not necessary |

If a tool is not installed, use the nearest one that is, or ask before you install on the user's own machine.

## 3. Make the ranked list

Show this table before you change code:

| Rank | Bottleneck | Evidence | Cost now | Possible gain | Risk |
| --- | --- | --- | --- | --- | --- |

Put the largest total cost first. Remove items that are too small to matter.

## 4. Search for the large win

Before small edits, examine the top items as if a 10x improvement exists. Treat this as a question to test, not as a fact. Look for:

- Work that is not necessary, or that runs more than once
- A poor algorithm or data structure
- Missing cache, batch or index
- Serial work that can run in parallel
- Files that are copied when they can be shared
- Checks that run on parts that did not change

If there is no large win, say so.

## 5. Fix

- Make one fix per bottleneck. Keep each fix in its own commit or branch.
- If there are two or more independent bottlenecks and subagents are available, give one bottleneck to each subagent. Use a separate git worktree for each. Tell the user first, because this uses more of their plan limit.
- Do not run benchmarks at the same time on one machine. They change each other's results.
- Do not give two agents the same files.
- Do not remove tests, checks, features or visual quality to get a better number unless the user agrees.

## 6. Prove it

For each fix:

1. Run the same workload with the same input, at least 3 times.
2. Compare the medians.
3. Run the tests again.
4. Revert the fix if the gain is inside the normal variation or if behaviour changed.

After you merge the fixes, measure the full workload again. Separate gains do not always add up.

## 7. Report

Keep it short:

| Fix | Before (median) | After (median) | Gain | Tests |
| --- | --- | --- | --- | --- |

Then state what you reverted, what you could not measure, and the next largest bottleneck. Do not push or merge unless the user asks.

## Save tokens and time

- Search first, then read only the parts you need. Do not read the same file twice.
- Skip generated files, large assets and build folders.
- Send long output to a file. Show only errors and a short summary.
- Keep replies short and in plain words.
