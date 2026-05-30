# Nokia-Hackathon
# Nokia FPGA Hackathon — Comprehensive Preparation Guide
### Digital Design & RTL Verification | AMD/Xilinx Focus

---

## Table of Contents

1. [Digital Logic Design Fundamentals](#1-digital-logic-design-fundamentals)
2. [Timing Analysis & Metastability](#2-timing-analysis--metastability)
3. [Hardware Description Languages (Verilog/SystemVerilog)](#3-hardware-description-languages-verilogsystemverilog)
4. [FPGA Architecture Basics](#4-fpga-architecture-basics)
5. [Quick Summary / Cheat Sheet](#5-quick-summary--cheat-sheet)

---

## 1. Digital Logic Design Fundamentals

### 1.1 Finite State Machines (FSMs)

#### Theory

A **Finite State Machine** is a sequential circuit that transitions between a finite number of states based on inputs and produces outputs based on its current state (and optionally inputs).

**Two dominant FSM models:**

| Property | Moore FSM | Mealy FSM |
|---|---|---|
| Output depends on | Current state only | Current state **and** current inputs |
| Output registered? | Yes (naturally) | No (combinational, glitch-prone) |
| Number of states | Typically more | Typically fewer |
| Latency | One extra clock cycle | Zero extra latency |
| Glitch risk | Low | Higher (input glitches propagate) |

**When to prefer each:**
- **Moore**: When clean, glitch-free outputs are critical (e.g., control signals driving other flip-flops).
- **Mealy**: When fewer states are needed or one-cycle-earlier output matters (e.g., handshake protocols).

#### State Encoding Strategies

| Encoding | Description | LUT Usage | Speed | Best For |
|---|---|---|---|---|
| Binary | Log₂(N) bits | Low | Medium | Low state count |
| One-Hot | 1 bit per state | High | Fast (simple decode) | FPGAs (rich FFs) |
| Gray Code | Adjacent states differ by 1 bit | Low | Medium | Counter-like sequences |
| Johnson | Shift-register based | Very Low | Medium | Small, regular sequences |

> **FPGA Tip:** AMD/Xilinx synthesis tools default to **one-hot encoding** for FSMs because FPGAs have abundant flip-flops and one-hot avoids complex combinational decoding logic.

#### State Reduction (Minimization)

Two states are **equivalent** (and can be merged) if:
1. They produce identical outputs for all input combinations.
2. For every input, they transition to equivalent next states.

**Algorithm:** Use an **implication table** (Mealy) or **partition refinement** (Moore). Equivalent states are merged to reduce hardware cost.

#### Combinational vs. Sequential Logic Pitfalls

**Combinational logic** computes outputs purely from current inputs (no memory). Key pitfalls:

- **Glitches / Hazards:** Transient incorrect outputs due to unequal propagation delays through different paths.
  - *Static-1 hazard:* Output momentarily goes 0 when it should stay 1.
  - *Solution:* Add consensus terms to the Boolean expression or register outputs.
- **Incomplete sensitivity lists** in Verilog `always @(...)` blocks → unintentional latches.
- **Combinational loops:** Output fed back to input without a register → oscillation or undefined behavior.

**Sequential logic** stores state in flip-flops. Key pitfalls:

- **Reset strategy:** Synchronous reset is synthesis-friendly and avoids timing issues; asynchronous reset can cause glitches during power-up/reset deassertion.
- **Clock enable vs. gating:** Never gate clocks with combinational logic on an FPGA — use the `CE` (clock enable) pin of flip-flops.
- **Blocking `=` in clocked always blocks:** Leads to simulation/synthesis mismatches (detailed in Section 3).

---

### MCQs — Digital Logic Design

---

**Q1.** A Moore FSM and an equivalent Mealy FSM are compared. Which statement is **most accurate**?

- A) The Moore FSM always has fewer states than the Mealy FSM.
- B) The Mealy FSM output is registered and thus glitch-free.
- C) The Moore FSM may require one additional clock cycle of latency compared to the Mealy FSM for the same sequence detection.
- D) One-hot encoding always produces fewer flip-flops than binary encoding.

**✅ Answer: C**

**Explanation:** In a Mealy FSM, outputs can change as soon as the input changes (within the same clock cycle). In a Moore FSM, outputs are a function of state only, so there is inherently one extra clock cycle of latency — the state must first be reached before the output reflects it. (A) is incorrect — Mealy typically has *fewer or equal* states. (B) is incorrect — Mealy outputs are combinational, not registered, making them glitch-prone. (D) is false; one-hot uses N flip-flops for N states vs. ⌈log₂N⌉ for binary.

---

**Q2.** In an FPGA design, which state encoding is typically **recommended by Xilinx synthesis tools** and why?

- A) Binary, because it minimizes the number of flip-flops used.
- B) Gray code, because it eliminates metastability between states.
- C) One-hot, because FPGAs have abundant flip-flops and it simplifies the next-state decode logic.
- D) Johnson, because it minimizes power consumption.

**✅ Answer: C**

**Explanation:** FPGAs have a very high flip-flop to LUT ratio. One-hot encoding uses more flip-flops (one per state) but makes next-state logic trivially simple — checking a single bit rather than decoding a binary vector. This trades cheap flip-flops for faster, simpler combinational logic, which improves timing. Xilinx XST/Vivado synthesis tools default to one-hot for this reason.

---

**Q3.** Two states S2 and S5 in a Moore FSM produce identical outputs. Under what additional condition can they be **merged**?

- A) They have the same number of outgoing transitions.
- B) For every possible input, they transition to the same next state or to each other.
- C) They are both reachable from the reset state.
- D) Their binary encodings differ by only one bit.

**✅ Answer: B**

**Explanation:** Two states are equivalent if they produce the same outputs AND for every input, they transition to equivalent (not necessarily identical) next states. States can transition to each other and still be equivalent — this is handled recursively in the implication table method. Reachability (C) is a separate concern (unreachable states are simply removed). Output equivalence alone (implied by the question stem) is necessary but not sufficient.

---

**Q4.** A combinational `always` block in Verilog has the sensitivity list `always @(a, b)` but the logic also depends on signal `c`. What is the **synthesis vs. simulation** behavior?

- A) Synthesis and simulation both ignore `c` entirely.
- B) Simulation may not update when only `c` changes, but synthesis will correctly infer combinational logic on all three signals.
- C) Synthesis will infer a latch on `c`, but simulation works correctly.
- D) Both synthesis and simulation will produce identical, correct results.

**✅ Answer: B**

**Explanation:** RTL simulators are event-driven: an `always` block only re-evaluates when a signal in its sensitivity list changes. If `c` is missing, simulation will not re-evaluate when only `c` changes — a **simulation bug**. However, synthesis tools analyze the *static data dependencies* of the code, not the sensitivity list literally (they may issue a warning), and will implement the correct combinational function on all signals. This creates a dangerous **sim/synth mismatch**. The fix is `always @(*)` or `always_comb` (SystemVerilog).

---

**Q5.** Which of the following will **definitely infer a latch** during synthesis in Verilog?

```verilog
// Option A
always @(*) begin
  if (sel) y = a;
  else     y = b;
end

// Option B
always @(*) begin
  if (sel) y = a;
  // no else
end

// Option C
always @(posedge clk) begin
  if (sel) y <= a;
  else     y <= b;
end

// Option D
always @(*) begin
  case (sel)
    2'b00: y = a;
    2'b01: y = b;
    2'b10: y = c;
    2'b11: y = d;
  endcase
end
```

- A) Option A
- B) Option B
- C) Option C
- D) Option D

**✅ Answer: B**

**Explanation:** A latch is inferred in combinational `always` blocks when a signal is **not assigned under all possible conditions** — the tool must "remember" the previous value when the condition is not met. Option B has no `else` clause, so `y` retains its value when `sel = 0` → latch. Option A is complete (both branches covered) → no latch. Option C is a clocked (sequential) block → D flip-flop, not a latch. Option D covers all 4 combinations of a 2-bit `sel` → no latch.

---

## 2. Timing Analysis & Metastability

### 2.1 Setup and Hold Time Constraints

#### Key Definitions

| Term | Symbol | Definition |
|---|---|---|
| Setup Time | $t_{su}$ | Data must be stable **before** the clock edge |
| Hold Time | $t_h$ | Data must remain stable **after** the clock edge |
| Clock-to-Q delay | $t_{cq}$ | Time from clock edge to valid output of a flip-flop |
| Combinational delay | $t_{logic}$ | Propagation delay through logic between flip-flops |
| Clock period | $T$ | Period of the clock |
| Clock skew | $\delta$ | Difference in clock arrival time between source and destination FF |

#### Timing Path Analysis

For a path from **Launch FF** → combinational logic → **Capture FF**:

**Setup Constraint (Data must arrive early enough):**

$$t_{cq} + t_{logic} + t_{su} \leq T + \delta_{skew}$$

Rearranged as **Slack** (positive slack = timing met):

$$\text{Slack}_{setup} = T_{available} - T_{required} = (T + \delta_{skew}) - (t_{cq} + t_{logic} + t_{su})$$

**Hold Constraint (Data must not arrive too early):**

$$t_{cq} + t_{logic} \geq t_h + \delta_{skew}$$

$$\text{Slack}_{hold} = (t_{cq,min} + t_{logic,min}) - (t_h + \delta_{skew})$$

#### Maximum Frequency Formula

From the setup constraint, solving for the minimum period $T_{min}$:

$$T_{min} = t_{cq} + t_{logic,max} + t_{su} - \delta_{skew}$$

$$f_{max} = \frac{1}{T_{min}} = \frac{1}{t_{cq} + t_{logic,max} + t_{su} - \delta_{skew}}$$

> **Key Insight:** Setup violations are fixed by **slowing the clock** or **reducing logic depth**. Hold violations are fixed by **adding delay** (buffers) or **restructuring logic** — they **cannot** be fixed by changing clock frequency.

---

### 2.2 Clock Domain Crossing (CDC) and Metastability

#### What is Metastability?

When a flip-flop's setup or hold time is violated, its output enters a **metastable state** — neither a valid 0 nor a valid 1. It will eventually resolve, but the resolution time is **theoretically unbounded** (exponentially distributed). The probability of still being metastable after time $t_r$ (resolution time):

$$P(\text{metastable after } t_r) \propto e^{-t_r / \tau}$$

where $\tau$ is the **metastability resolution time constant** of the flip-flop technology (smaller = faster resolution = safer).

**Mean Time Between Failures (MTBF)** for a synchronizer:

$$MTBF = \frac{e^{t_r/\tau}}{f_{clk} \cdot f_{data} \cdot T_W}$$

where $T_W$ is the metastability window of the flip-flop.

#### CDC Strategies

**1. Two-Flop Synchronizer (for single-bit control signals):**

```
Signal_A_domain ──► FF1 ──► FF2 ──► Safe_B_domain
                   (clk_B)  (clk_B)
```
- FF1 may go metastable; FF2 samples it one cycle later.
- FF2 output is statistically very unlikely to be metastable.
- **Valid only for single-bit signals** — multi-bit data requires different approaches.

**2. Handshake Synchronizer:**
- Sender asserts `req`, waits for synchronized `ack`.
- Data bus held stable throughout. Safe for multi-bit data at the cost of throughput.

**3. Asynchronous FIFO (Gray Code Pointer-based):**
- Used for **high-throughput, multi-bit data streams** (e.g., Ethernet packet buffers).
- Write and read pointers are **binary-to-Gray converted** before crossing domains.
- Only **one bit changes at a time** in Gray code → safe to synchronize with 2-flop synchronizer.
- Most common CDC structure in telecom line cards (e.g., between a MAC and a PHY operating at different clocks).

**4. Pulse Synchronizer:**
- One-clock-cycle pulse in domain A stretched or toggle-synchronized into domain B.
- Uses a toggle FF + 2-flop synchronizer + edge detect.

#### CDC Checklist

- Never directly sample multi-bit combinational buses across clock domains.
- Always use Gray code or handshake for multi-bit CDC.
- Constrain CDC paths in XDC with `set_false_path` or `set_max_delay -datapath_only`.
- Use `CDC` analysis tools (Vivado CDC report, Questa CDC, Cadence JasperGold CDC) to verify.

---

### MCQs — Timing Analysis & Metastability

---

**Q1.** A flip-flop has $t_{cq} = 0.3\,\text{ns}$, $t_{su} = 0.2\,\text{ns}$, and the combinational logic between two flip-flops has a maximum delay of $2.5\,\text{ns}$. Assuming zero clock skew, what is the **maximum operating frequency**?

- A) 500 MHz
- B) 333 MHz
- C) 400 MHz
- D) 250 MHz

**✅ Answer: B**

**Explanation:**

$$T_{min} = t_{cq} + t_{logic,max} + t_{su} = 0.3 + 2.5 + 0.2 = 3.0\,\text{ns}$$

$$f_{max} = \frac{1}{3.0\,\text{ns}} = 333.3\,\text{MHz}$$

---

**Q2.** A timing report shows **setup slack = +0.3 ns** and **hold slack = −0.15 ns**. Which statement is correct?

- A) The design meets both setup and hold timing and is functional.
- B) The design has a setup violation that can be fixed by reducing the clock frequency.
- C) The design has a hold violation that cannot be fixed by reducing the clock frequency.
- D) The design has a hold violation that can be fixed by increasing the clock frequency.

**✅ Answer: C**

**Explanation:** Positive setup slack means setup is met. Negative hold slack (−0.15 ns) means a **hold violation exists** — data changes too quickly after the clock edge. Hold violations are **independent of clock period** (they involve minimum delays, not the period). Reducing clock frequency makes the period longer, which does not help hold — the data-to-clock edge relationship at the *same clock edge* doesn't change. The fix is to **add buffer delay** in the data path or restructure logic. Answer D is incorrect for the same reason — changing frequency in either direction does not fix hold.

---

**Q3.** In a two-flop synchronizer used for CDC, what is the purpose of the **second flip-flop** specifically?

- A) To re-synchronize the signal to the source clock domain.
- B) To provide a full clock cycle for the first flip-flop to resolve any metastability before being sampled.
- C) To double the signal amplitude and ensure valid logic levels.
- D) To filter out glitches from combinational logic in the source domain.

**✅ Answer: B**

**Explanation:** When a signal crosses clock domains, the first flip-flop (FF1) may sample it at a time that violates setup/hold, potentially entering metastability. The second flip-flop (FF2) waits an **entire clock cycle** of the destination domain before sampling FF1's output. This gives FF1 approximately one full clock period to resolve its output to a valid logic level. The probability of FF1 *still* being metastable after ~1 ns (a full 1 GHz cycle) is astronomically small. FF2 is not about signal levels or glitch filtering.

---

**Q4.** An asynchronous FIFO uses Gray-coded read/write pointers for CDC. Why is **Gray code** essential here?

- A) Gray code pointers are easier to decode in FIFO full/empty logic.
- B) Only one bit of the pointer changes per increment, making it safe to synchronize with a 2-flop synchronizer.
- C) Gray code reduces the power consumption of the FIFO.
- D) Gray code prevents FIFO overflow conditions.

**✅ Answer: B**

**Explanation:** Multi-bit binary counter words can have multiple bits changing simultaneously during an increment (e.g., `0111 → 1000` changes all 4 bits). If these bits arrive at the destination domain at slightly different times and are sampled by a synchronizer, the sampled value could be any of the 16 possible intermediate states — completely corrupting the pointer. Gray code guarantees that **exactly one bit changes** per count step, so even if that one bit is sampled metastably, the worst case is a pointer value that is off by ±1 — a valid and safe state. The 2-flop synchronizer then handles that single bit safely.

---

**Q5.** Which Vivado XDC constraint is appropriate for a properly designed 2-flop CDC path where metastability is intentionally managed?

- A) `set_input_delay`
- B) `set_max_delay -datapath_only`
- C) `set_multicycle_path`
- D) `set_clock_uncertainty`

**✅ Answer: B**

**Explanation:** `set_max_delay -datapath_only` tells the timing analysis tool to check that the data path delay from source FF to the synchronizer FF1 is within one destination clock period (to prevent multi-cycle sampling issues), while **suppressing hold analysis** on that path (since hold analysis across domains is not meaningful — the source and destination are asynchronous). `set_false_path` can also be used, but `set_max_delay -datapath_only` is preferred because it retains the max-delay check. `set_multicycle_path` is for intentionally slow paths within the same domain. `set_input_delay` is for I/O timing.

---

## 3. Hardware Description Languages (Verilog/SystemVerilog)

### 3.1 Blocking vs. Non-Blocking Assignments

#### The Fundamental Rule

| Assignment | Operator | Used In | Behavior |
|---|---|---|---|
| **Blocking** | `=` | Combinational `always` blocks | Executes sequentially, immediately; RHS evaluated and assigned before next statement |
| **Non-Blocking** | `<=` | Clocked (sequential) `always` blocks | RHS evaluated immediately, assignment **deferred** to end of time step |

#### Golden Rules
1. Use `<=` (non-blocking) for all **register assignments** in clocked `always` blocks.
2. Use `=` (blocking) for all assignments in **combinational** `always` blocks.
3. **Never mix** blocking and non-blocking in the same clocked `always` block.

#### Code Tracing Example

**Scenario 1: Non-blocking (CORRECT for registers)**

```verilog
always @(posedge clk) begin
  a <= b;   // Schedule: a ← current b
  b <= a;   // Schedule: b ← current a
end
```
*Behavior:* At the clock edge, both RHS values (`b` and `a`) are sampled **simultaneously** (their current values). After the time step, `a` gets old `b`, `b` gets old `a` → **swap** ✅

**Scenario 2: Blocking (WRONG in clocked blocks — causes phantom pipeline)**

```verilog
always @(posedge clk) begin
  a = b;    // Execute NOW: a ← current b
  b = a;    // Execute NOW: b ← current a (which is already new b!)
end
```
*Behavior:* After line 1, `a` = old `b`. Line 2 assigns `b` = `a` = old `b`. Both `a` and `b` end up with old `b`. The swap **fails** ❌. Synthesis may create different behavior than simulation.

---

### 3.2 Latch Inference

#### When Latches Are Inferred (Combinational `always` blocks)

**Cause 1: Missing `else` in `if-else`**

```verilog
// LATCHES y — not driven when sel=0
always @(*) begin
  if (sel) y = data_in;
  // Missing: else y = something;
end
```

**Cause 2: Incomplete `case` without `default`**

```verilog
// LATCHES y for inputs 2'b10 and 2'b11
always @(*) begin
  case (sel)
    2'b00: y = a;
    2'b01: y = b;
    // Missing 2'b10, 2'b11, and no default
  endcase
end
```

**Fix 1:** Add `else y = <default_value>;` or assign default at top of block:

```verilog
always @(*) begin
  y = 1'b0;    // Default assignment — prevents latches
  if (sel) y = data_in;
end
```

**Fix 2:** Use `casez`/`casex` carefully, or add `default: y = 1'b0;` in `case`.

**Fix 3 (SystemVerilog):** Use `always_comb` — the tool **warns** if a latch would be inferred. Use `always_ff @(posedge clk)` for sequential logic — the tool **errors** if non-FF behavior is implied.

---

### 3.3 Synthesizable vs. Non-Synthesizable Constructs

| Construct | Synthesizable? | Notes |
|---|---|---|
| `always @(posedge clk)` | ✅ Yes | Flip-flops |
| `always @(*)` / `always_comb` | ✅ Yes | Combinational logic |
| `assign` (continuous) | ✅ Yes | Wires |
| `initial` block | ⚠️ Partial | Synthesizable in FPGAs for FF init; not for behavioral modeling |
| `#delay` (e.g., `#10 a = 1`) | ❌ No | Simulation only |
| `$display`, `$monitor`, `$finish` | ❌ No | Simulation tasks only |
| `wait(signal)` | ❌ No | Simulation only |
| `force` / `release` | ❌ No | Simulation only |
| `real` data type | ❌ No | Not synthesizable |
| `integer` (used as loop var) | ✅ Yes | If loop is static/unrollable |
| `for` loop (fixed bounds) | ✅ Yes | Unrolled at compile time |
| `while` / `forever` loop | ❌ No | Simulation only (unless bounded) |
| Multidimensional arrays | ✅ Yes (SV) | SystemVerilog packed/unpacked |

---

### MCQs — Verilog/SystemVerilog

---

**Q1.** What does the following code simulate and synthesize to?

```verilog
always @(posedge clk) begin
  q1 <= d;
  q2 <= q1;
end
```

- A) Both q1 and q2 capture `d` at the same time (parallel assignment).
- B) q1 captures `d`, and q2 captures the **previous** value of q1 — a 2-stage shift register.
- C) q1 captures `d`, and q2 captures the **new** value of q1 (same as `d`).
- D) This code creates a combinational loop and is invalid.

**✅ Answer: B**

**Explanation:** Non-blocking assignments evaluate all RHS values **at the current time step** before performing any assignments. At the clock edge: RHS of q1 = current `d`; RHS of q2 = **current q1** (not updated yet). After the time step: q1 = old d; q2 = old q1. This is a classic **2-stage pipeline / shift register**. If blocking assignments (`=`) were used instead, q2 would get the new value of q1 (same as `d`) — a single-stage register replicated.

---

**Q2.** Identify the bug in the following SystemVerilog module:

```verilog
module mux_4to1 (
  input  logic [1:0] sel,
  input  logic       a, b, c, d,
  output logic       y
);
  always_comb begin
    case (sel)
      2'b00: y = a;
      2'b01: y = b;
      2'b10: y = c;
    endcase
  end
endmodule
```

- A) `always_comb` cannot be used with `case` statements.
- B) The `output logic` declaration is incorrect; it should be `output wire`.
- C) The `case` statement is missing the `2'b11` case and a `default`, which will cause a latch despite using `always_comb`.
- D) There is no bug; this is a valid 4-to-1 mux implementation.

**✅ Answer: C**

**Explanation:** Even with `always_comb` (which correctly infers the sensitivity list), if not all output values are covered for all input combinations, synthesis infers a **latch** to hold the last value. `always_comb` will generate a **compiler warning** (or error in strict mode) for this, but it does not prevent the latch from being inferred. Fix: add `default: y = 1'b0;` inside the `case` statement. The `output logic` declaration is perfectly valid in SystemVerilog (B is wrong). Option D ignores the coverage issue.

---

**Q3.** What is the **simulation output** of the following code snippet, assuming initial values `a=0`, `b=1`?

```verilog
initial begin
  a = b;    // blocking
  b = a;    // blocking
  $display("a=%0b, b=%0b", a, b);
end
```

- A) `a=1, b=0` (swap succeeded)
- B) `a=1, b=1` (b gets new value of a)
- C) `a=0, b=1` (no change)
- D) `a=0, b=0`

**✅ Answer: B**

**Explanation:** Blocking assignments execute **sequentially**. Step 1: `a = b` → a becomes 1 (old b). Step 2: `b = a` → b becomes 1 (new a, which is already 1). Result: `a=1, b=1`. The swap **fails** with blocking assignments. To swap registers, use non-blocking assignments or a temporary variable with blocking assignments: `tmp = a; a = b; b = tmp;`.

---

**Q4.** Which SystemVerilog construct provides **compile-time guarantees** that a block will synthesize only to flip-flop behavior (not latches or combinational logic)?

- A) `always @(posedge clk or negedge rst_n)`
- B) `always_comb`
- C) `always_ff @(posedge clk)`
- D) `always @(*)`

**✅ Answer: C**

**Explanation:** `always_ff` is a SystemVerilog construct that explicitly declares intent for flip-flop inference. Tools will **flag an error** if the block contains constructs that would not synthesize to flip-flop behavior (e.g., if non-clocked assignments appear). `always @(posedge clk)` is the Verilog-2001 equivalent but gives no such compile-time checking. `always_comb` is for combinational logic. `always @(*)` is for combinational but provides no enforcement of flip-flop intent.

---

**Q5.** A designer writes the following for a 32-bit pipeline register:

```verilog
always @(posedge clk) begin
  pipe_reg = data_in;  // blocking assignment
end
assign data_out = pipe_reg;
```

What is the **likely synthesis vs. simulation problem**?

- A) `data_out` will not update because `assign` cannot read `reg` types.
- B) The blocking assignment in a clocked block may produce correct simulation but unpredictable synthesis results, potentially creating combinational pass-through instead of a register.
- C) This is a valid pipeline register with no issues.
- D) The `assign` statement will create a latch for `data_out`.

**✅ Answer: B**

**Explanation:** Using blocking (`=`) in a clocked `always` block creates a **sim/synth mismatch risk**. In simulation, blocking assignments in an `always @(posedge clk)` block execute sequentially and in order. Synthesis tools will typically still infer a register, but the behavior when multiple blocking assignments interact in the same block, or when this register feeds other logic in the same block, can differ. The **best practice** is `pipe_reg <= data_in;` with non-blocking to clearly communicate intent and guarantee simulation matches synthesis. (A) is wrong — `assign` can read `reg` types. (D) is wrong — `assign` creates a wire, not a latch.)

---

## 4. FPGA Architecture Basics

### 4.1 Internal FPGA Structures

#### Look-Up Tables (LUTs)

A **LUT** (Look-Up Table) is the fundamental logic element of an FPGA. An N-input LUT implements **any** Boolean function of N inputs by storing all $2^N$ possible output values in a tiny SRAM.

- **Xilinx 7-Series, UltraScale, UltraScale+:** 6-input LUTs (64-bit SRAM each)
  - Can be split into two independent 5-input LUTs sharing inputs
- **LUT as RAM (LUTRAM):** Distributed RAM using LUT SRAM cells for small memories
- **LUT as Shift Register (SRL):** Chain of LUT SRAM cells for shift registers without using external FFs

#### Flip-Flops (Registers)

- Each LUT in Xilinx devices is paired with **2 flip-flops** (in UltraScale: 8 FFs per CLB site)
- Features: synchronous/asynchronous set/reset, clock enable (`CE`), configurable initial value
- **Always use CE pin** for gated clocking — never gate the clock signal with combinational logic

#### Configurable Logic Block (CLB) — Xilinx UltraScale

```
CLB
├── SLICE L (LUT-based logic)
│   ├── 4× 6-input LUTs
│   ├── 8× Flip-Flops
│   ├── MUX (F7, F8, F9 for wider functions)
│   └── Carry Chain (CARRY8) for fast arithmetic
└── SLICE M (additionally supports LUTRAM and SRLs)
```

#### Block RAM (BRAM)

BRAMs are dedicated, hardened memory blocks offering high-density, high-speed storage.

| Feature | Xilinx BRAM (36K) |
|---|---|
| Capacity | 36 Kb (configurable as 18K + 18K) |
| Ports | True Dual-Port (TDP): 2 independent R/W ports |
| Clock | Each port can use a different clock |
| Width | Configurable: ×1, ×2, ×4, ×9, ×18, ×36, ×72 |
| Pipeline | 1 or 2 cycles output register (improves timing) |
| Init | Can be pre-loaded with `$readmemh`/`$readmemb` |

**BRAM vs. LUTRAM selection:**
- **BRAM:** Large memories (>512 bits), dual-port needed, better power
- **LUTRAM:** Small, distributed memories (<256 bits), async read needed, read-first required

#### DSP Slices

Dedicated hardened blocks for arithmetic operations (multiply-accumulate).

| Feature | Xilinx DSP48E2 (UltraScale) |
|---|---|
| Pre-Adder | 27-bit subtraction before multiplier |
| Multiplier | 27×18 = 45-bit product |
| Post-Adder/Accumulator | 48-bit MACC (Multiply-ACCumulate) |
| Cascade | P output can cascade directly to next DSP |
| Pattern Detect | Built-in comparator for overflow detection |

**Applications in telecom:** FIR filters, FFT butterfly units, CRC computation, rate matching.

**Inference tip:** Write clean `(a * b) + c` Verilog — synthesis tools infer DSP slices automatically. Use `(* use_dsp = "yes" *)` attribute to force DSP inference.

---

### 4.2 FPGA vs. ASIC Trade-offs

| Criterion | FPGA | ASIC |
|---|---|---|
| **NRE Cost** | Near-zero (no mask set) | Very high ($1M–$100M+ for advanced nodes) |
| **Unit Cost** | High (even at volume) | Very low at high volume |
| **Performance** | Limited (5–10× slower than ASIC) | Maximum (custom optimized) |
| **Power** | Higher (SRAM config overhead) | 10–100× lower for same function |
| **Time-to-Market** | Days–weeks | 12–24 months |
| **Reconfigurability** | Full (in-field updates) | None |
| **IP Protection** | Moderate (bitstream encryption) | High (metal layers hidden) |
| **Design Risk** | Low (fix bugs in field) | Very high (re-spin = months + $$) |
| **Density** | Lower | Maximum |

**When to choose FPGA in telecom:**
- Protocol offload engines (OTN framing, Ethernet PCS)
- DSP acceleration (beamforming, predistortion) at early production ramp
- Network equipment with evolving standards (5G NR, FlexE)
- Control plane processing with changing algorithms
- Low-to-medium volume (< 100K units)

---

### MCQs — FPGA Architecture

---

**Q1.** A Xilinx UltraScale+ FPGA's 6-input LUT is configured to implement a function of only 4 inputs. What is the **most efficient use** of the remaining LUT capacity?

- A) The remaining inputs must be tied to GND to avoid undefined behavior.
- B) The LUT can be split into two independent 5-input LUT functions, one using the 4-input function and another implementing a second unrelated 5-input function.
- C) The synthesis tool can implement a second, independent function using the remaining input capacity of the same LUT.
- D) The LUT is wasted; a second LUT must be used for any additional logic.

**✅ Answer: C**

**Explanation:** Xilinx 6-input LUTs (O6 output) can be fractured into two 5-input LUTs (O5 and O6 outputs) that **share the same 6 inputs** but produce independent outputs. If one function uses only 4 inputs, synthesis can pack a second, completely independent function into the same LUT using the O5 output — this is called **LUT packing** or **LUT fractured mode**. Modern Vivado synthesis/implementation aggressively packs LUTs this way to improve density. It is not a simple "remaining inputs" scenario (B), but a specific architectural feature.

---

**Q2.** A designer wants to implement a 4K × 16-bit single-port synchronous memory in a Xilinx UltraScale FPGA. Which resource is **most appropriate** and why?

- A) Distributed LUTRAM, because it supports asynchronous read.
- B) Block RAM (BRAM), because the memory size exceeds what is efficiently implemented in LUTs.
- C) UltraRAM (URAM), because all single-port memories must use URAM.
- D) Flip-flops, because they provide the fastest read access.

**✅ Answer: B**

**Explanation:** 4K × 16 bits = 65,536 bits of memory. A single 36K BRAM can hold 32K bits wide or a 4K-deep × 9-bit (effectively 4K × 8b with parity), but two 18K BRAMs or one 36K BRAM in 16-bit mode covers this exactly. Implementing 64K bits in LUTRAM would consume approximately 1024 six-input LUTs — very wasteful. LUTRAM is preferred for small, distributed memories (typically <512 bits) or when asynchronous read is required. URAM (UltraScale+) is 288K-bit and overkill for 64K bits. Flip-flops for memory are prohibitively resource-intensive (one FF per bit).

---

**Q3.** In a Xilinx DSP48E2 slice, the **pre-adder** is useful for implementing which common DSP function more efficiently?

- A) Complex number multiplication (I/Q processing)
- B) Symmetric FIR filters
- C) Fast Fourier Transform (FFT) twiddle factor generation
- D) CRC-32 computation

**✅ Answer: B**

**Explanation:** A **symmetric FIR filter** has coefficients that are mirrored around the center (e.g., h[0]=h[N], h[1]=h[N-1]…). Instead of two multiplications per symmetric tap pair, the **pre-adder** computes `(x[n] + x[n-N])` *before* the multiplier, then multiplies by the single shared coefficient. This reduces the number of DSP slices required by nearly half compared to a non-symmetric implementation. A 64-tap symmetric filter needs only 32 DSPs instead of 64. Complex multiplication (A) requires 3-4 DSPs in a specialized cascade pattern. CRC (D) is XOR-based and does not use DSPs.

---

**Q4.** A telecom line card FPGA design processes OTN frames at 100 Gbps. The design needs to be **upgraded in the field** to support a new FEC algorithm. Which property of FPGAs makes this possible, and what is the associated risk vs. ASIC?

- A) FPGAs support partial reconfiguration; the risk is higher latency than ASIC.
- B) FPGAs are fully reconfigurable via bitstream update; the risk is the update window during which the line card is service-affecting.
- C) FPGAs can be reprogrammed via JTAG without power cycling; there is no associated risk.
- D) FPGAs use metal layers for routing, allowing field modification; the risk is increased power consumption.

**✅ Answer: B**

**Explanation:** FPGAs store their configuration in SRAM-based configuration cells. A new bitstream (implementing the updated FEC algorithm) can be downloaded in the field (via PCIe, SPI flash, JTAG, or ICAP for partial reconfiguration). **Full reconfiguration** requires re-loading the entire device, which is **service-affecting** — the line card goes offline during the update (typically <100 ms for modern large FPGAs, but still a disruption). **Partial Reconfiguration (PR)** in AMD/Xilinx allows updating a region of the FPGA while the rest continues operating — reducing service impact. Option A is partially correct (PR exists), but the primary risk is service disruption, not just latency. Option C underestimates operational risk. Option D is completely wrong — FPGAs use SRAM-based routing, not metal.

---

**Q5.** When comparing FPGA and ASIC for a 5G NR massive MIMO beamforming accelerator targeting 10 million units per year, which is the **better long-term choice** and why?

- A) FPGA, because it supports in-field algorithm updates as 5G standards evolve.
- B) ASIC, because at 10 million units/year volume, the lower per-unit cost and power will far offset the NRE investment.
- C) FPGA, because FPGA DSP slices are faster than ASIC multipliers.
- D) ASIC, because FPGAs cannot implement the required DSP algorithms.

**✅ Answer: B**

**Explanation:** At **10 million units/year**, the economics decisively favor ASIC. A $20M NRE cost (lithography masks, design team) amortizes to just $2 per unit — trivial compared to the FPGA premium. ASIC power consumption is typically 10–100× lower than an equivalent FPGA function, which is critical in power-constrained base station radios. ASIC performance (GHz clock speeds, 5–10× logic density) far exceeds FPGA for this class of workload. Option A is valid in *early deployment or standards-volatile phases* (FPGAs are often used for 5G pre-standard development), but at volume production, ASIC wins. Option C is false — FPGA DSP slices operate at lower frequencies than ASIC custom multipliers. Option D is false — FPGAs absolutely can implement DSP, just at higher cost and power.

---

## 5. Quick Summary / Cheat Sheet

> **Last-minute review — scan before entering the exam**

---

### FSM Quick Reference

```
Moore: Output = f(State)              → Glitch-free, one cycle latency
Mealy: Output = f(State, Input)       → Faster, fewer states, glitch risk

State Encoding on FPGA:
  One-Hot → Default (Xilinx), simple decode, uses more FFs
  Binary  → Fewer FFs, complex decode, better for ASIC

Latch-free FSM: Always assign default output at top of always block
```

---

### Timing Formulas — At a Glance

$$\boxed{f_{max} = \frac{1}{t_{cq} + t_{logic,max} + t_{su}}}$$

$$\boxed{\text{Setup Slack} = T_{clk} - (t_{cq} + t_{logic} + t_{su})}$$

$$\boxed{\text{Hold Slack} = (t_{cq,min} + t_{logic,min}) - t_h}$$

```
Setup violation → Slack < 0 → Fix: reduce logic depth, add pipeline stage, or slow clock
Hold  violation → Slack < 0 → Fix: add buffers/delay, CANNOT fix with slower clock
```

---

### CDC Decision Tree

```
Signal crossing clock domains?
  ├─ Single-bit control signal → 2-Flop Synchronizer
  ├─ Multi-bit data (low rate) → Handshake + 2-Flop Sync
  └─ Multi-bit data (high throughput) → Async FIFO with Gray-coded pointers
                                           └─ Gray: only 1 bit changes per count → safe
```

---

### Verilog/SystemVerilog Rules

```
Clocked always block:  always_ff @(posedge clk) → use <= (non-blocking)
Combinational block:   always_comb              → use =  (blocking)

Latch is inferred when:
  ✗ Missing else in combinational if-else
  ✗ Missing default in case (or not all cases covered)
  ✓ Fix: assign default at top: y = 0; if (...) y = ...;

Non-synthesizable: #delays, $display, initial (behavioral), wait(), real

Swap with <=:  a <= b; b <= a;  ✅ (simultaneous, correct swap)
Swap with =:   a  = b; b  = a;  ❌ (sequential, both become old_b)
```

---

### FPGA Structure Quick Facts

| Resource | Xilinx UltraScale+ | Key Use |
|---|---|---|
| LUT | 6-input, fracturable to 2×5-input | Logic, LUTRAM (<512b), SRL |
| FF | 2 per LUT (8 per CLB) | Registers, pipeline stages |
| BRAM | 36Kb, True Dual-Port | Large memories (>512b) |
| URAM | 288Kb, pseudo-dual-port | Ultra-large packet buffers |
| DSP48E2 | 27×18 MAcc, 48-bit accum | FIR, FFT, CRC, MACC |
| CLB | SLICE L + SLICE M | Contains LUTs + FFs + Carry |

---

### FPGA vs. ASIC — 30-Second Decision

```
Choose FPGA when:
  • Volume < 100K units
  • Standards still evolving (need field updates)
  • Time-to-market critical (<6 months)
  • Prototype / pre-production phase

Choose ASIC when:
  • Volume > 1M units
  • Power budget is extremely tight
  • Maximum performance required
  • Proven, stable algorithm/protocol
```

---

### Common Exam Traps — Watch Out For!

1. **Hold vs. Setup:** Hold violations → add delay. Setup violations → add pipeline or slow clock. Never confuse the fix.
2. **Blocking in clocked blocks:** Always use `<=` in clocked `always` blocks. Using `=` causes subtle bugs.
3. **Latch inference:** Any unassigned output path in combinational logic = latch. Default assignment at top of block prevents it.
4. **One-hot on FPGA:** More FFs but faster logic — this is a **feature**, not a waste.
5. **Gray code FIFO:** Gray code is for CDC safety, not for full/empty detection (that uses binary comparison of synchronized pointers).
6. **Mealy output timing:** Mealy outputs can glitch because they're combinational functions of inputs — may need output registering.
7. **BRAM latency:** BRAM has 1–2 cycle read latency. Do not expect BRAM to behave like an async array.
8. **DSP pre-adder:** Enables symmetric FIR with half the DSPs — a very common exam/interview topic.
9. **`set_false_path` vs. `set_max_delay -datapath_only`:** Both can be used for CDC, but the latter retains the max delay check and is preferred.
10. **`initial` blocks:** Synthesizable in FPGAs (for FF initialization), but NOT synthesizable for behavioral testbench code.

---

*Guide prepared for Nokia FPGA Hackathon Entrance Exam — Digital Design & RTL Verification Track*
*Coverage: FSM Design · Timing Analysis · Verilog/SystemVerilog · AMD/Xilinx FPGA Architecture*
