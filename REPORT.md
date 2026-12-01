# BloodLink
*CPSC 335 · Algorithm Engineering · Final project report*

## 1. Team and project

**Alfonso Valle and Soheil Douzandeh**

BloodLink models how a regional blood center could share units among hospitals before they expire. We chose it because the same cooler and the same available units can produce different outcomes depending on how they are packed. The same dataset also lets us compare courier routes and scan labels for recalled lots.

## 2. Links

GitHub · [github.com/alfonsovalle06/BloodLink-Project](https://github.com/alfonsovalle06/BloodLink-Project)

Streamlit Community Cloud · [bloodlink-cpsc335-group12.streamlit.app](https://bloodlink-cpsc335-group12.streamlit.app/)

## 3. Self-check result

All eight algorithm sections passed the instructor's checker. Its rules check found no banned built-in shortcuts. The nine supplied pytest tests also passed on the shared code at commit `7eaf604`.

![BloodLink terminal output from Soheil’s Mac showing eight passing sections and a successful rules check](report-assets/self-check.png)

*Figure 1. Output of `python3 check_project.py` on Soheil’s Mac.*

<div class="page-break"></div>

## 4. Big-O table

Here, *n* is the number of input items, *C* is the cooler capacity, and *V* and *E* are the vertex and edge counts. For text search, *n* is the text length and *m* is the pattern length. For tours, *s* counts delivery stops, excluding the blood center.

| Part | Function | Time | Why |
|:--|:--|:--|:--|
| 1 | `build_index` | O(n) expected | Each record takes a constant number of hash lookups or inserts on average. |
| 2 | `merge_sort` | O(n log n) | Each recursion level merges n items in total, over about log₂ n levels. |
| 2 | `lower_bound` | O(log n) | Each comparison discards about half the remaining search interval. |
| 3 | `MinHeap.push` / `pop` | O(log n) | An entry moves at most the height of the binary heap. |
| 4 | `greedy_select` | O(n log n) | Sorting by value per slot dominates the single pass that fills the cooler. |
| 5 | `dp_select` | O(nC) | The table checks each item at every capacity. Reconstructing the choices takes one backward pass. |
| 6 | `bfs_reachable` | O(V + E) | The queue visits each reachable vertex once and scans its adjacency list. |
| 6 | `dijkstra` | O((V + E) log V) | On this simple graph, each successful relaxation adds a heap entry with logarithmic processing cost. |
| 6 | `mst_kruskal` | O(V + E log E) | Initializing components takes O(V). Sorting edges dominates the union-find operations. |
| 7 | `kmp_search` | O(n + m) | Building the prefix table takes O(m). The scan uses it to reuse earlier matches in O(n). |
| 8 | `tour_brute_force` | O(s · s!) | The code tries s! orders and sums s + 1 travel legs for each tour. |
| 8 | `tour_heuristic` | O((p + 1)s²) | Nearest neighbor takes O(s²). Each 2-opt pass can inspect O(s²) pairs. Here p counts accepted improvements before the final pass. |

<div class="page-break"></div>

## 5. Doubling tests

These are measurements from BloodLink's **Speed report** tab. Each time is the fastest of three runs, in milliseconds. The ratio compares each time with the previous row. The two functions use different input sizes.

| Merge sort items | Time (ms) | Ratio | DP capacity | Time (ms) | Ratio |
|--:|--:|--:|--:|--:|--:|
| 2,000 | 3.112 | — | 250 | 0.888 | — |
| 4,000 | 6.953 | 2.23× | 500 | 2.325 | 2.62× |
| 8,000 | 16.086 | 2.31× | 1,000 | 4.506 | 1.94× |
| 16,000 | 33.769 | 2.10× | 2,000 | 9.182 | 2.04× |
| 32,000 | 73.161 | 2.17× | 4,000 | 20.809 | 2.27× |

**Merge sort.** Doubling the list made the sort take 2.10 to 2.31 times as long. Each level has twice the merge work, and doubling adds another level. That fits O(n log n).

**Dynamic programming.** With 40 items fixed, doubling capacity doubled the number of table columns approximately. The measured ratios ranged from 1.94 to 2.62. The overall trend fits O(nC). Small timing and allocation differences have the largest effect on the shortest runs.

## 6. Greedy vs dynamic programming

With **15 candidate units** and **18 cooler slots**, the two algorithms chose different packs.

| | Units packed | Slots used | Simulated patients helped |
|:--|--:|--:|--:|
| Greedy | 4 | 17 of 18 | 76 |
| Dynamic programming | 5 | 18 of 18 | 80 |

The two packs shared three units, accounting for 12 slots and 56 patients. That left six slots. Greedy chose BU-28077, worth 20 patients in five slots. BU-23434 and BU-62030 each had the same value per slot, but the stable sort kept BU-28077 earlier. DP took both three-slot units for 24 patients. The two smaller units filled the remaining six slots and helped four more patients.

![Greedy and dynamic programming in BloodLink with 18 cooler slots and 15 candidates](report-assets/greedy-dp.png)

*Figure 2. The Greedy vs DP tab with the same candidate pool and capacity for both algorithms.*

<div class="page-break"></div>

## 7. The NP-hard part

**Courier route.** A tour starts at the Regional Blood Center, visits each selected hospital once, and returns to the center. For St. Clara Medical, Coastline Hospital, Pine Grove Clinic, Westview Medical, and Harbor Regional, exhaustive search found a **94-minute** tour. Nearest neighbor followed by 2-opt took **97 minutes**. The heuristic was **3 minutes (3.2%)** above the optimum. On the app's default seven-stop selection, both methods found **98 minutes**.

**Five-second cutoff.** On Soheil’s Mac, brute force checked all 362,880 possible orders for nine stops in 0.316 seconds, well under five seconds. Nine stops is the largest exact search the app supports. The shortest route took 103 minutes of simulated driving. The heuristic route took 105 minutes, two minutes longer.

**Why 50 stops is impractical.** With a fixed starting point, this implementation tries every ordering of the other stops. At 50 stops that is 50!, about 3.04 × 10⁶⁴ orders. Adding one more stop multiplies the number of tours by 51.

## 8. Limitations

1. The cooler model assigns each unit a fixed patient-benefit score. It does not match the shipment to a particular hospital's current requests, so the score is a comparison within the simulation.
2. The routing graph uses fixed travel times. The shortest modeled route can change if real traffic or road closures change those times.

## 9. Contributions

We used the suggested work split in the README to plan our roles.

**Alfonso Valle.** Alfonso implemented the core algorithms and submitted the project setup check. He also set up and shared the GitHub repository.

**Soheil Douzandeh.** Soheil diagnosed the binary search issue and verified that all eight parts passed on his Mac. He documented the performance results and prepared the report and demo walkthrough. He deployed BloodLink to Streamlit Community Cloud and verified public access on his phone using cellular data.
