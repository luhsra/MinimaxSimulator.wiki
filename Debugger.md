The tab 'debugger' is used for the simulation of the Minimax machine and the microcode.

<p align="center">
[[images/tab_debugger.png]]
</p>

Therefore the memory table is also placed here. Below this there is a list of registers showing the currently stored value of the register which is editable by double clicking it. The current result of the ALU is display too.
On the right side below the ALU result a simplified version of the signal table is shown. Only toggling the breakpoint setting is possible from within the debugger. Pressing [[images/btn_sim_start.png]] starts the simulation mode.

| Button | Action |
| ------------- | ------------- |
| [[images/btn_sim_step.png]] | simulates one step of the machine |
| [[images/btn_sim_run.png]] | runs the microcode up to the next breakpoint or until the program finished |
| [[images/btn_sim_reset.png]] | resets the simulation to the starting state |
| [[images/btn_sim_stop.png]] | quits the simulation mode |