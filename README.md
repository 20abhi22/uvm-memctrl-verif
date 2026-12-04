# uvm-memctrl-verif

> 🚧 **In development.** The checklist below shows what is built so far.

A SystemVerilog/UVM verification environment for a 32-bit APB SRAM memory controller.

## Design under test
- 32-bit APB slave interface
- 1 KB SRAM
- Configurable wait states (driven through `PREADY`)
- Error response (`PSLVERR`) on out-of-range access

## Verification environment
- **UVM:** agent (driver, monitor, sequencer), environment, and a scoreboard with a reference memory model
- **Stimulus:** constrained-random and directed sequences (address ranges, back-to-back, read-after-write, out-of-range)
- **Coverage:** functional covergroups (address ranges, operation × wait-state crosses, read-after-write)
- **Assertions:** SVA checks on the APB protocol
- **Regression:** a Python script that runs tests × seeds and prints a pass/fail summary
- **Simulator:** EDA Playground (commercial SV/UVM simulators)

## Roadmap
- [ ] APB SRAM controller RTL
- [ ] UVM skeleton: seq_item, sequencer, driver, monitor, agent, env, base test
- [ ] Scoreboard + reference memory model
- [ ] Constrained-random + directed sequences, virtual sequence
- [ ] Covergroups + coverage report
- [ ] SVA APB protocol checks; injected-bug demo
- [ ] Python regression script
- [ ] README: block diagram, coverage results, how to run
