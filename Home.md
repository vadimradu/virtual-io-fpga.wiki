#**Virtual I/O module**
***
## Project description
The project is aimed at implementing a module that can read the outputs of a Verilog/VHDL module, or provide input for that module.
It implements a number of 8bit registers that can be read or written from the host application.

## Module overview
`--	Interface signals used in top level entity port:`
`--		mclk		- master clock, generally 50Mhz osc on system board`
`--		pdb		- port data bus`
`--		astb		- address strobe`
`--		dstb		- data strobe`
`--		pwr		- data direction (described in reference manual as WRITE)`
`--		pwait		- transfer synchronization (described in reference manual as WAIT)`
`