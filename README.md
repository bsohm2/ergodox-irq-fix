# ErgoDox Infinity I2C/UART IRQ Priority Fix

Investigation and fix for the right-half disconnect issue on ErgoDox Infinity keyboards in modern QMK versions.
n## About This Project

This project investigates and documents the root cause of right-half disconnects on the ErgoDox Infinity in modern QMK versions.

**IMPORTANT UPDATE (May 2026):** The actual root cause turned out to be different than initially suspected. Rather than an I2C/UART IRQ priority conflict, the issue is a **ChibiOS Kinetis USB driver crash** that has been fixed by Hydra in QMK PR #25963 and ChibiOS-Contrib PR #432.

**Status:** Investigation archived. Root cause identified and fixed upstream.

**What changed:**
- Previous hypothesis: IRQ priority conflict (I2C and UART at same priority)
- Actual cause: USB ISR crash in ChibiOS driver
- Solution: Applied via Hydra PRs (see ergodox-firmware for details)

**This repository now serves as:**
- Historical record of the investigation
- Reference for debugging similar Kinetis USB issues
- Testing framework for USB stability verification

**For active firmware:** See [ergodox-firmware](https://github.com/bsohm2/ergodox-firmware) which includes the fixes.

## Problem Statement

The ErgoDox Infinity right half "disconnects" (becomes unresponsive) after a few keypresses in QMK versions post-0.14.0.

### Root Cause

- **I2C LED driver** (IS31FL3731) communicates at **ChibiOS IRQ priority 12**
- **UART split communication** (right half sync) runs at **ChibiOS IRQ priority 12**
- Both same priority = **I2C bursts starve the UART RX ISR**
- UART loses sync, right half stops responding
- Currently "fixed" with workaround: `SPLIT_MAX_CONNECTION_ERRORS 65535` (disables error threshold)

### Why QMK 0.14.0 Works

- Pre-0.14.0 had different IRQ scheduling
- No I2C/UART conflict at priority 12
- Right half stays connected reliably

### Why Modern QMK Breaks

- Changes to ChibiOS interrupt handling
- I2C priority not adjusted when UART was implemented
- Problem persists even in latest QMK (2024+)

## Solution Approaches

### Approach 1: Adjust ChibiOS IRQ Priorities (Preferred)

**Goal:** Separate I2C and UART to different priority levels

```c
// Raise I2C priority to avoid UART conflict
// OR lower UART priority while keeping I2C high

// Option A: I2C at priority 10, UART at priority 12
// Option B: I2C at priority 14, UART at priority 12
```

**Files to Modify:**
- `platforms/chibios/drivers/i2c_master.c` - I2C IRQ priority
- `platforms/chibios/drivers/serial_usart.c` - UART IRQ priority
- `platforms/chibios/boards/ergodox_infinity_config.h` - Board-specific overrides

**Difficulty:** Medium (requires ChibiOS knowledge)

### Approach 2: I2C Burst Optimization

**Goal:** Reduce I2C transaction time to minimize UART starvation

```c
// Increase I2C clock speed
// Batch LED updates
// Reduce I2C transaction frequency
```

**Difficulty:** Low-Medium (firmware tuning)

### Approach 3: UART Optimization

**Goal:** Make UART more resilient to I2C interference

```c
// Increase UART baud rate
// Add retransmit logic
// Implement flow control
```

**Difficulty:** Medium (protocol changes)

### Approach 4: Disable LED Matrix on Modern QMK

**Goal:** Remove I2C conflict by disabling LED driver

```c
#define LED_MATRIX_ENABLE no
```

**Trade-off:** Loses keyboard lighting (not ideal)

## Investigation Tasks

- [ ] Document ChibiOS version in QMK 0.14.0 vs modern QMK
- [ ] Analyze I2C driver code differences
- [ ] Analyze UART driver code differences
- [ ] Test IRQ priority reassignments
- [ ] Measure I2C burst duration
- [ ] Profile UART error rates under I2C load
- [ ] Create minimal reproducer test case

## Testing Strategy

### Before Any Changes
```bash
# Baseline: QMK 0.14.0 with workaround
qmk compile -kb ergodox_infinity -km default
# Expected: Right half stable, no disconnects
```

### After Each Fix
```bash
# Flash and test in bootloader loop
# Type rapid keys on both halves
# Monitor for disconnects
# Check OLED display stability
# Run stress tests (held keys, rapid switching)
```

### Success Criteria
- Right half responds to all keypresses
- No disconnects after 10+ minutes of use
- Works with LED matrix ENABLED
- No significant latency increase
- Works with modern QMK (4.0+)

## File Structure

```
.
├── README.md                    # This file
├── investigation/
│   ├── CHIBIOS_VERSIONS.md     # ChibiOS version analysis
│   ├── I2C_ANALYSIS.md         # I2C driver investigation
│   ├── UART_ANALYSIS.md        # UART driver investigation
│   └── TEST_RESULTS.md         # Benchmark results
├── fixes/
│   ├── approach1_irq_priority/ # IRQ priority adjustment
│   ├── approach2_i2c_optimize/ # I2C burst optimization
│   ├── approach3_uart_optimize/# UART resilience
│   └── approach4_disable_led/  # LED disable fallback
├── qmk_fork/                   # QMK fork with fixes applied
├── test_firmware/              # Test keymaps and utilities
└── docs/
    ├── CHIBIOS_PRIMER.md      # ChibiOS basics
    ├── QMK_SPLIT_PROTOCOL.md  # How split keyboards work
    └── DEBUGGING.md            # Debugging IRQ issues
```

## Research References

### Key QMK Issues
- [#1076 - Right half disconnects](https://github.com/qmk/qmk_firmware/issues/1076)
- [#19420 - Interconnect broken](https://github.com/qmk/qmk_firmware/issues/19420)

### ChibiOS Documentation
- [ChibiOS Kernel](http://chibios.sourceforge.net/)
- [IRQ Priority Documentation](http://chibios.sourceforge.net/)

### Similar Projects
- [ErgoDox EZ LED Fix](https://github.com/zsa/qmk_firmware/)
- [Keebio Split Keyboard Fixes](https://docs.keeb.io/)

## Hypothesis

**Primary Hypothesis:** I2C and UART IRQ priority conflict is the root cause

**Supporting Evidence:**
- Works fine in QMK 0.14.0 (no I2C at priority 12)
- Workaround disables error detection (masks I2C starvation)
- Disabling LEDs eliminates problem (removes I2C)
- Occurs randomly/under load (scheduler dependent)

**Alternative Hypotheses:**
- I2C clock speed too slow
- UART baud rate too aggressive
- ChibiOS scheduler change between versions
- Hardware defect (less likely, consistent across units)

## Timeline & Milestones

**Phase 1: Investigation (Weeks 1-2)**
- [ ] Analyze ChibiOS versions
- [ ] Identify exact IRQ conflict points
- [ ] Create test harness

**Phase 2: Fix Development (Weeks 3-5)**
- [ ] Implement Approach 1 (IRQ rebalance)
- [ ] Test on physical hardware
- [ ] Benchmark performance impact

**Phase 3: Validation (Weeks 6-8)**
- [ ] Extended stress testing
- [ ] Test with all three keymaps
- [ ] Verify LED functionality preserved
- [ ] Document final solution

**Phase 4: Integration (Weeks 9+)**
- [ ] Create PR to QMK
- [ ] Address community feedback
- [ ] Upstream merge

## Contributing

Interested in helping debug this?

1. Clone this repo
2. Run investigation tasks
3. Document findings in `investigation/`
4. Submit PR with results

## Contact

Questions about the investigation? Open an issue or reach out.

