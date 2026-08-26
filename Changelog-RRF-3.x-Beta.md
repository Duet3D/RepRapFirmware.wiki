# RepRapFirmware changes from 3.7.0-beta.3 to 3.7.0-beta.4

## Upgrade notes
- Probe type P3 (alternate analog) is no longer supported. The purpose of this type was to allow two different probes to be used before proper support for multiple probes was added to RRF.

## New features
- Added endstop type `M574 S5`, which homes against the encoder of a driver on a CAN-connected board instead of against StallGuard. It triggers when the motor falls behind the commanded position by the first value of `M569.1 E`, works in open loop as well as closed loop mode, and needs no tuning
- Added `M569.1 B` parameter to configure a position error deadband that is applied while no movement is commanded, to stop closed loop drivers reacting to encoder noise at standstill. See [#1258](https://github.com/Duet3D/RepRapFirmware/issues/1258)

## Bug fixes
- A homing move that used a stall endstop on a CAN-connected board jerked the axis back to almost the start of the move when the endstop triggered
- A stall endstop on a CAN-connected board stayed triggered after the homing move ended, until the next homing move

# RepRapFirmware changes from 3.7.0-beta.2 to 3.7.0-beta.3

## Upgrade notes
- [INDX tool board] You must re-run heater tuning after upgrading from an earlier firmware version in order to calibrate the heater.
- [INDX tool board] If you have configured a load cell probe (type 12), the `G31 P` trigger threshold is now in grams instead of raw ADC counts. Multiply your previous threshold by the `M558 V` scale to convert it.
- M116 with no parameters now waits for the tools used by the motion system it is running on, for tools that are not allocated to any motion system, and for slow heaters. Previously it waited only for the current tool and slow heaters.

## New features
- Added `M574 E` parameter to bind a general-purpose input port (created using `M950 J`) that terminates `G1 H1 E` moves. Loading moves stop when the input becomes active and unloading moves stop when it becomes inactive. `P-1` reverts to using stall detection. See [#822](https://github.com/Duet3D/RepRapFirmware/issues/822)
- The P parameter of M116 now accepts multiple tool numbers, and `M116 P` with no tool numbers waits for all tools. See [#1240](https://github.com/Duet3D/RepRapFirmware/issues/1240)
- Added `M564 R` parameter to control what happens when a relative move exceeds the axis limits. `M564 R1` (the default) clamps the move to the limits, `M564 R0` throws an error as for absolute moves.
- General-purpose input ports can now be fed by a filament monitor, using `M950 J C"fm<N>.switch"` for the filament sensing switch or `M950 J C"fm<N>.motion"` for its motion detection. See [#1185](https://github.com/Duet3D/RepRapFirmware/issues/1185)
- General-purpose input ports can also be fed by the triggered state of a Z probe using `M950 J C"probe<N>"`; combined with `M574 E` this lets a load cell probe terminate filament loading moves when the filament presses against the nozzle
- Calibration data of filament monitors on CAN-connected boards is now reported in the object model. See [#756](https://github.com/Duet3D/RepRapFirmware/issues/756)
- Rotating magnet filament monitors now report their AGC value, and laser filament monitors on CAN-connected boards report their shutter value. See [#756](https://github.com/Duet3D/RepRapFirmware/issues/756)
- Error messages generated when tuning a heater on a CAN-connected board now include the reason for the failure
- Added Z probe type 12 (load cell probe) for probes on CAN-connected boards, with the `M558 V` parameter setting the scale in grams per count
- Load cell probes are now tared automatically when the probe is created and again at the start of each probing move, so no manual taring is needed before probing
- The `G31 P` trigger threshold for load cell probes is now specified in grams and may be negative to trigger when the force falls to the threshold
- Added `M558 U` parameter to define a safe window for the load cell preload in grams; probing is refused if the preload measured at the start of a probing move is outside this window
- Probing with a load cell probe is refused if the load cell reading is invalid because the cell is dead or saturated
- The baseline of a load cell probe now tracks slow drift continuously between probing moves and is held for the duration of each probing move
- Added `M558.4` command to tare a load cell probe manually
- G68 without parameters now reports the current rotation angle and centre
- Marked the memory management fault dispatcher as externally visible, in preparation for building with link-time optimisation
- [Duet + SBC] The Files menu of an attached 12864 display now works, and no longer tries to mount an SD card
- [TOOLINDX] Improved handling of the inductive heater, including calibration of the coil drive and fast detection of missing tool
- [TOOLINDX] The load cell input now reports state changes as each ADC sample is taken, so it triggers a probing move within about 1ms instead of at the status reporting interval

## Object model changes
- Added field `sensors.filamentMonitors[].filamentPresent`, which is reported for filament monitors that can detect the presence of filament
- Field `sensors.filamentMonitors[].calibrated` is now populated for filament monitors on CAN-connected boards too
- Added field `sensors.filamentMonitors[].agc` for rotating magnet filament monitors, reported for monitors on CAN-connected boards too
- Field `sensors.filamentMonitors[].shutter` is now reported for laser filament monitors on CAN-connected boards
- Added object `sensors.probes[].loadCell` for load cell probes, containing `force` (relative to the last tare), `gramsPerCount`, `preload` (the load measured at the last tare) and `preloadWindow` (the `M558 U` limits)
- `sensors.probes[].value` for load cell probes reports the tared reading, with the tare baseline in raw counts as a second element

## Bug fixes
- The step interrupt guard could be lifted by a memory allocation while linear move segments were being added, allowing the step ISR to run inside the guarded region
- A move that could not be planned was executed anyway
- The user position was not updated after an M558.1 calibration scan or a G29 grid probe, so it stayed at the value from before the scan
- A Z probe created by M558 was leaked if configuring it afterwards failed
- The number of decimal places used for the result of min() and max() was taken from the second operand instead of the larger of the two
- CAN configuration messages containing an array parameter were built incorrectly if a further parameter followed the array
- The position reported by rotating magnet filament monitors lagged one report behind
- The position reported by laser filament monitors was extracted using the wrong bit mask
- Creating or deleting an input port with `M950 J` updated the sequence number of the object model inputs key instead of the sensors key, so DWC and DSF did not pick up the change
- Fixed possible divide-by-zero when performing extruder-only moves on mixing tools
- In 3.7.0-beta.2 it was not possible to tune a heater on an expansion board, see [#1255](https://github.com/Duet3D/RepRapFirmware/issues/1255)
- [Duet 3 Mini Ethernet] The Ethernet task stack could overflow, resulting in a restart due to a Hard Fault
- [Duet + SBC] The code buffer could get out of sync after defragmentation when the last block held no pending codes
- [Duet 3 MB6HC] The junction speed limit was calculated wrongly when an axis moved in the negative direction, which forced the previous move to a complete stop. See [#1249](https://github.com/Duet3D/RepRapFirmware/issues/1249)
- [Duet 3 MB6HC] Leadscrew adjustment moves had no effect on Z drivers running in phase stepping mode
- [Duet 3 expansion and tool boards] If a spin lockup was detected then the expansion or tool board reset with the software reset reason given as Assertion Failure instead of as Heat Task Stuck
- [Duet 3 expansion and tool boards with I2C support] If a reset was commanded when an I2C transaction was in progress, the I2Ctransaction was aborted, which could prevent the I2C device being re-initialised after the reset 

# RepRapFirmware changes from 3.7.0-beta.1 to 3.7.0-beta.2

## Upgrade notes
- If you are using a Z probe on a CAN-connected board and your Z motor(s) is/are also on CAN-connected boards then you may need to reduce the configured trigger height a little in the M558 command for the Z probe.

## New features
- Added F parameter to M575 to allow communication with Modbus devices that require a parity bit, see [1196](https://github.com/Duet3D/RepRapFirmware/issues/1196)
- Added M950 B parameter to allow an ambient temperature sensor to be specified for a tool heater (for use with heated chambers)
- Relative G0 and G1 moves are now stop at machine limits instead of throwing errors if they would go outside the limits
- When a driver on an expansion board is stopped by a homing switch or probe also on an expansion board, the stop position is more accurate because the latency in sending the message from the switch or prove over CAN is compensated for
- Simulation speed has been improved
- When a sequence of move from standstill involves no CAN-connected drives, the delay before starting the first move is reduced from 50ms to 10ms
- Added M959 command to shut down heaters etc. on CAN-connected boards that lose communication with the main board
- [Duet 3 Mini WiFi] Added support for Duet 3 Mini WiFi version 1.03
- [Duet + SBC] Use high drive strength on SBC MISO pin to help support higher SPI clock rates
- [Duet + SBC] Improved the detection of restarted SPI transfers
- [TOOL1LC] [EXP1XD] Improved the maximum step rate available especially when input shaping is used

## Object model changes
- Added field `move.currentMove.filePosition`
- `boards[0].firmwareDate` now includes the firmware build time

## Bug fixes
- In beta.1 the default colour order for Neopixel/WS2812-type LED strips connected to tool/expansion boards was incorrect
- The USB subsystem was not properly shut down during a software reset
- Fixed pause/resume when in CNC mode and the pause occurred before a GCode line that uses an implied G0 or G1 command, see [871](https://github.com/Duet3D/RepRapFirmware/issues/871)
- Fixed duplicate execution of urgent commands (e.g. M122) received over USB
- Fixed deadlock when the pause.g file was aborted because of an error
- Fixed invalid user position after an aborted move
- Fixed blocking M591 command from macro file in standalone mode
- Fixed slow probing when using a Z probe on a CAN-connected board
- Fixed extrusion stopping when 3rd order motion is enabled
- When USB disconnected incomplete lines of GCode were left in the buffer, causing the following command to be processed incorrectly
- When probing at a defined point the user position wasn't updated after the move to the dive height above probe point, so it stayed at the trigger height until the next move
- [Duet 3 MB6HC] [Duet 3 MB6XD][Duet 3 Mini Ethernet] Corrected handling of multicast mDNS packets

# RepRapFirmware changes from 3.6.3 to 3.7.0-beta.1

## Upgrade notes
- **Duet 2 is no longer supported because of flash memory constraints.** It may still be possible to compile a binary for Duet 2 if some configuration options are removed (e.g. support for linear delta kinematics).
- The M408 command has been withdrawn. This means that **old versions of PanelDue with ATSAM3S2BA processors (which have too little flash memory to run version 3 firmware) are no longer supported**.
- **Multiple motion systems are no longer supported on the Duet 3 Mini** due to RAM constraints.
- Due to object model changes, **any attached PanelDue must be upgraded to firmware 3.7.0 or later**; otherwise the PanelDue will not detect or display bed or chamber heaters, also PanelDue firmware versions prior to 3.5.2 will not recognise linear delta kinematics. The 3.7.0 PanelDueFimware is backwards-compatible so that it also works with 3.6.x series firmware.
- **HTTP protocol is no longer enabled by default**. You can use the M586 command in config.g to enable HTTP or HTTPS. If you are using a WiFi module on the 6HC, `M586 I1 P0 S1` can be used to enable it there.
- The IAP files (the files used to update the main board firmware: Duet3_SDiap32_Mini5plus.bin, Duet3_SDiap32_MB6HC.bin and Duet3_SDiap32_MB6XD.bin) have been updated. You must upload these files to the SD card, because firmware 3.7 cannot use the old files to upgrade to future 3.7 series firmware or downgrade to older firmware. The new files also work with 3.6 series firmware, so if you downgrade to 3.6.x there is no need to downgrade these files.
- All Duet 3 main boards now provide two CDC channels over USB. This means that **in M575 commands, device 1 is now the second USB CDC device, device 2 is the first serial port, and device 3 is the second serial port**. In consequence, **if you have a PanelDue attached to the first serial port then in the M575 command in config.g that sets up that port you must change P1 to P2**. If you wish to be able to switch between 3.6.x and 3.7.x firmware then you can use a conditional block in config.g like this:
```
if take(boards[0].firmwareVersion,3) = "3.6"
  M575 P1 B57600 S4                  ; Set auxiliary serial port baud rate and require CRC (for PanelDue)
else
  M575 P2 B57600 S4                  ; Set auxiliary serial port baud rate and require CRC (for PanelDue)
```
- In previous releases, when the machine was in FDM mode and a G0 or G1 command with no H parameter commanded a move to an unreachable position (as defined by the axis limits set by M208, the machine kinematics and the configured bed radius if applicable), RRF would limit the position to the reachable area and execute the move without any warning. In RRF 3.7 such a move is treated as illegal, just as it was already when the machine is in Laser or CNC mode.
- The M301 and M304 commands are no longer supported
- When the echo command is used to echo an array the elements are now enclosed in [ ] instead of { } and if any array elements or parts of elements are characters or strings, they are enclosed in appropriate quotation marks.
- The semantics of some object model expressions has changed, in cases where the expression would previously have reported an error. The changes are:
  - `exists(E[n])` when `E` is not an array returns `false` instead of reporting an error
  - `exists(#E)` when `E` is not an array returns `false` instead of reporting an error
  - `exists(E.f)` when `E` is not an object with a field `f` returns `false` instead of reporting an error
  - `E[n]`, `#E` and `E.f` when `E` has the value `null` return `null` instead of reporting an error.
- When evaluating expressions in GCode commands the `^` operator can now be used to concatenate arrays as well as strings. This means that an expression of the form `e1 ^ e2` where `e1` and `e2` are both arrays is treated differently. In RRF 3.6.x and earlier, `e1` and `e2` are converted to strings and these strings are concatenated. In RRF 3.7.0 the arrays are concatenated and the result is an array, which will only be converted to a string if the context requires it (e.g. if it is an argument of the `echo` command). So a command such as `echo [1,2] ^ [3,4,5]` will give different results depending on the RRF version.

## New features
- Added support for TLS over Ethernet in standalone mode (6HC/6XD/Mini5+) and TLS over WiFi in standalone mode when the WiFi module is a ESP32S3 (e.g. MB6HC with optional WiFi module). This requires the `M552 T1` parameter to be present when the network interface is enabled for the first time after start-up. TLS protocols can be enabled using the `M586 T1` switch. See [HTTPS setup.md](https://github.com/Duet3D/RepRapFirmware/blob/3.7-dev/HTTPS%20setup.md) for instructions on how to generate suitable TLS certificates.
- The M669 K parameter now accepts kinematics names in place of kinematics numbers. The old numbers of existing kinematics numbers are still supported for backwards compatibility. Any new kinematics added to RRF will not have kinematics numbers.
- The mechanism for adding new kinematics to RRF has changed. It is no longer necessary to allocate a unique kinematics number to each new kinematics; a unique short name is used instead. Adding new kinematics no longer requires changes to existing source files.
- All Duet 3 main boards now provide two CDC channels over USB. Until we produce a new device driver, Windows Device Manager shows them both as "USB Serial port". Linux hosts typically show them as "/dev/ttyACM0" and "/dev/ttyACM1". Debug messages are sent to the first one. Recommendation: use the first channel for normal commands, and the second channel only for non-blocking commands that return status information (e.g. M409, M105, M114, M119) and for emergency commands (e.g. M112, M108, M111, M122).
- Implemented M581.1 (triggering on an object model expression becoming true). See [741](https://github.com/Duet3D/RepRapFirmware/issues/741).
- Least-recently-used sector caching is now used when reading/writing files on the SD card, resulting in improved performance in some situations.
- M140 and M141 now allow each bed or chamber heater number to be mapped to multiple physical heaters.
- In expressions the preferred way to express an array is now to enclose the elements in `[ ]` instead of in `{ }`. Using `[ ]` has the advantages that an empty array can be expressed, and a single element array can be expressed without needing a trailing comma.
- In expressions the `^` operator may now be used to concatenate arrays.
- Two-slope pressure advance is implemented. This provides for one pressure advance constant being used up to a specified pressure advance distance and a second constant (normally a lower value, or zero) being used above that. See the documentation for the M572 command.
- IP and MAC address parameters to M-commands may now be string expressions when running in standalone mode. Previously this was permitted in SBC mode only.
- Many error messages now include the filename of the command that provoked the error as well as the line and column numbers
- When a default event handler is invoked and it produces a pop-up message (e.g. because a heater fault occurred), that message is also logged to the DWC console
- [Duet 3] The Bondtech INDX tool head is supported. The CAN/USB switch on the tool board must be set to CAN. You can either use the Bondtech link board (in which case the switch on that board must be set to CAN) or the Duet 3 Tool Distribution Board version 1.0 to connect it to your Duet 3 system.
- [Duet 3 MB6HC] [Duet 3 MB6XD] CAN-FD bit rate switching is supported. It should work reliably when the only expansion boards on the CAN bus are additional 6HC or 6XD boards used in expansion mode. Further work needs to be done to determine whether it can work reliably with other expansion or tool boards when there is a lot of CAN traffic. See [Enabling bit rate switching](https://docs.duet3d.com/en/User_manual/Machine_configuration/CAN_connection#enabling-bit-rate-switching) for more details.
- [Duet 3 MB6HC] Third-order motion control (sometimes referred to as S-curve acceleration) is supported experimentally. See [Support for third-order motion control](https://docs.duet3d.com/en/User_manual/RepRapFirmware/Third_order_motion) for details. Jobs may take longer to run when third-order motion control is used. In part this is because RRF (unlike some other firmwares) continues to enforce the maximum acceleration configured in M201, so the average acceleration will be lower than when using second-order motion. Third-order motion is not yet supported on any expansion boards.

## Object model changes
- Most of the kinematics names in the object model have changed. In particular, "delta" has been replaced by "linearDelta" and "Rotary Delta" has been replaced by "rotaryDelta". Other kinematics names have dropped the capitalization of the first letter.
- Added `move.motionSystems[]` to report per-motion-system values. Each element contains fields `currentMove` (with fields `acceleration`, `deceleration`, `distance`, `duration`, `extrusionRate`, `requestedSpeed`, `topSpeed`), `currentTool`, `nextTool`, `previousTool`, `printingAcceleration`, `restorePoints[]`, `rotation`, `speedFactor`, `travelAcceleration`, `userPosition[]`, `virtualEpos` and `workplaceNumber`.
- The fields/objects in `move` and `state` that correspond to the fields/object now provided in `move.motionSystems[]` are now flagged as obsolete, except for `move.axes[].userPosition`.
- Replaced fields `heat.bedHeaters` and `heat.chamberHeaters` by `heat.bedHeaterMapping` and `heat.chamberHeaterMapping`. These are arrays of arrays, corresponding to the ability to map a bed or chamber heater to multiple physical heaters in RRF 3.7.
- Added field `move.extruders[].pressAdv` containing fields `k0` (the initial pressure advance constant), `k1` (the pressure advance constant used above the threshold pressure advance distance) and `d` (the threshold pressure advance distance). If single-slope pressure advance is configured then the value of `d` is infinite but will be reported as `null` due to the limitations of JSON. Field `move.extruders[].pressureAdvance` is now flagged as obsolete; its value is the same as `move.extruders[].pressAdv.k1`.
- Added field `boards[].drivers[].config` with fields `direction` and `mode`. These correspond to the values set in the most recent M569 command for that driver, or the defaults if they have not been set explicitly.
- Added fields `ledStrips[].colorOrder` and `ledStrings[].maxLeds`

## Bug fixes
- All bug fixes from 3.6.3 are included.

# RepRapFirmware 3.6.2-beta.1

## Upgrade notes and breaking changes:
- Object model fields `inputs[N].feedRate` and  `state.restorePoints[N].feedRate` are reported differently when G20 is in effect. See under Object Model Changes.

## New features:
- Implemented P68 option for M500, see [1160](https://github.com/Duet3D/RepRapFirmware/issues/1160)
- G68 rotation is now implemented per motion system instead of globally
- G68 rotation is now saved in the resurrect.g file, see [1159](https://github.com/Duet3D/RepRapFirmware/issues/1159)
- M208 now reports axis limits to 2 decimal places, the same as in the object model
- Maximum allowed babystepping in relative mode is increased from 1mm to 10mm
- Minimum retraction temperature can now be set higher than minimum extrusion temperature, see [1171](https://github.com/Duet3D/RepRapFirmware/issues/1171)
- Minimum allowed feedrate has been reduced from 0.01mm/sec to 0.001mm/sec, see [1172](https://github.com/Duet3D/RepRapFirmware/issues/1172)
- Whenever the response to a command is returned in JSON format (for example, because the command always returns JSON, or returns JSON when a particular parameter is provided, or the input channel is in PanelDue mode), if a line number was provided with the command (i.e. N and a number at the start of the line of GCode) then that line number is included in the response as a `"line":nnnn field`. This does not apply to some responses, in particular responses from M112, M122 or M408, and to responses from meta commands such as `echo`.
- [Duet 3] Default CAN timings have been adjusted to make the system better able to handle long CAN buses. To use the new timings on expansion boards you will need to use M952 to set the expansion board bit rate again.
- [Duet 3] New versions of the CANiap files (these are used on the SD cards of main boards used as expansion boards, to allow firmware updating over CAN) and tool/expansion board bootloaders are available. The new versions allow updating firmware when the CAN bit rate is set to 1Mbit/sec, 500kbit/sec or 250kbit/sec. Previous versions only worked ay 1Mbit/sec. See [Duet3Bootloader releases](https://github.com/Duet3D/Duet3Bootloader/releases).
- [Duet 3 Mini] [Duet MB6HC] [Duet MB6XD] If initialisation of the Ethernet PHY chip fails, this fact is recorded and the Ethernet status reported by M122 is "initFailed" where previously it would have been "establishingLink"
- [TOOL1RR] [F3PTB] The temperature reported by the "drivers" temperature sensor is now the actual temperature reported by the TMC2240 driver instead of a value based on the over temperature warning and error flags
- [EXP1HCL] The MT6835 magnetic encoder is supported experimentally as an alternative to the AS5047D

## Internal enhancements
- G1 Fxxx commands with no axis or extrusion parameters are processed more efficiently, see [1113](https://github.com/Duet3D/RepRapFirmware/issues/1113)
- Some error messages have been updated, for example to use common text where different commands used different messages that had the same meaning

## Object model changes
- Field `inputs[N].feedRate` used to return the current feed rate converted to mm/min from inches/min if G20 was in effect. It now returns the raw value without any conversion.
- Field `state.restorePoints[N].feedRate` used to return the feed rate saved n the restore point converted to mm/min from inches/min if G20 was in effect. It now returns the raw value without any conversion.

## Bug fixes:
- When object cancellation was used, under some circumstances the first move after skipping a cancelled object was performed at too high a speed, which could lead to skipped steps, see [1161](https://github.com/Duet3D/RepRapFirmware/issues/1161)
- After a tool change the extruder position reported in the object model was sometimes incorrect, see [1162](https://github.com/Duet3D/RepRapFirmware/issues/1162)
- After simulating a file the tool position was sometimes incorrect, see [1154](https://github.com/Duet3D/RepRapFirmware/issues/1154)
- G2/G3 commands that are invalid according to the NIST standard because the endpoint was too far away from the arc did not raise an error, see [914](https://github.com/Duet3D/RepRapFirmware/issues/914)
- In the M122 report the unused stack reported for each task was 4 words too high because it did not allow for the canary
- If a M400 command was used in pause.g then any babystepping commanded while the job was paused did not happen until the job was resumed. See [1169](https://github.com/Duet3D/RepRapFirmware/issues/1169)
- If M292 S# was used to enable logging and was subsequently disabled using M929 S0 then DWC and DSF were not notified of the change to `state.logLevel`. See [1174](https://github.com/Duet3D/RepRapFirmware/issues/1174).
- When using a Duet with attached Single Board Computer, under rare conditions file GCodes could be queued by RRF while the machine is pausing. This could lead to unexpected moves when the print was cancelled or resumed. See [1177](https://github.com/Duet3D/RepRapFirmware/issues/1177).
- When G20 was used to change the units to inches, the wrong distances and speeds were used for commands that moved rotary axes but no linear axes. See [1182](https://github.com/Duet3D/RepRapFirmware/issues/1182)
- The numbers of Prepare and NoMove underruns reported by M122 for each DDA ring were always zero because they were not recorded. Prepare underruns no longer occur so reporting of these has been removed. NoMove underruns are now recorded.
- When an error message included the G- or M- command that provoked it, any fractional part of the command was not reported. For example, an error message provoked by an incorrect M569.1 command would be reported as resulting from a M569 command.
- When M571 was used the output was active only for moves with both forward extrusion and XY movement, instead of for all moves with forward extrusion as in firmware prior to 3.6.0. See [1191](https://github.com/Duet3D/RepRapFirmware/issues/1191).
- When an attached SBC was used, if the last command in the stop.g file was a G1 command then the system would stop responding to movement commands, see [1192](https://github.com/Duet3D/RepRapFirmware/issues/1192)
- [Duet 2 + DueX5] if a heater was controlled from the DueX5 then in some configurations the system might occasionally reset with cause "Heat task stuck"
- [Duet 3] Fixed a possible issue with object cancellation when the first move of the next object to be printed after a cancelled object included extrusion
- [Duet 3 MB6HC] When phase stepping was enabled on extruders the extrusion amount was incorrect, see [1175](https://github.com/Duet3D/RepRapFirmware/issues/1175).
- [Duet 3 MB6HC] If phase stepping was enabled while a job was being executed then a movement error occurred, see [1166](https://github.com/Duet3D/RepRapFirmware/issues/1166)
- [Duet 3 MB6HC] When phase stepping was enabled the motion system might freeze and the board reset with an Out Of Memory error after a little while, see [1165](https://github.com/Duet3D/RepRapFirmware/issues/1165)
- [Duet 3 MB6HC] When phase stepping was enabled, under some conditions the machine became stuck in the Busy state, see [1158](https://github.com/Duet3D/RepRapFirmware/issues/1158)
- [Duet 3 MB6HC] When phase stepping was enabled the amount of movement was sometimes incorrect, especially for extruders, because the code might use the microstep factor for the wrong drive, see [1175](https://github.com/Duet3D/RepRapFirmware/issues/1175)
- [Duet 3 EXP3HC] [Duet 3 EXP1HCL] [Duet 3 TOOL1RR] [Duet 3 F3PTB] If CAN debugging was enabled using M122 B# P4 S1 then after a little while the expansion board reset because of a stack overflow. This bug might also affect TOOL1LC, EXP1XD and SZP boards. See [1173](https://github.com/Duet3D/RepRapFirmware/issues/1173).
- [Duet 3 TOOL1LC] The board might run out of RAM if a combination of complex input shaping, a sequence of short moves and filament monitoring was used.  See [1170](https://github.com/Duet3D/RepRapFirmware/issues/1170). Free RAM has been increased by about 2kb in this release.

# RepRapFirmware changes from 3.6.0-beta.4 to 3.6.0-rc.1

## Upgrade notes since beta.4:
- If you are using the experimental facility to use a scanning Z probe in touch mode, you will need to calibrate the touch mode threshold parameter, which has replaced the touch mode sensitivity parameter. Failure to do so may cause the nozzle to crash into the bed.

## New features since beta.4:
- M558.3 to use a scanning Z probe in touch mode has changed. The algorithm to sense nozzle contact with the bed has been improved and the M558.3 V parameter now represents a threshold, which works in reverse compared to the previous use where is represented a sensitivity. See the Upgrade Notes above.
- The USB port can now be switched into PanelDue mode (support for this may not be complete)
- When serial Scara or Polar kinematics is configured, the kinematics parameters are now available in the object model
- The M36 response now includes any customInfo found in the GCode file, although there is a known issue with this feature, see [1096](https://github.com/Duet3D/RepRapFirmware/issues/1096)
- [Duet 3 MB6HC][Duet 3 MB6HD] Debouncing is now applied to all IO_x inputs and tacho inputs. The debounce time constant is currently set to 60us, which means that glitches shorter than 60us will definitely be ignored and input changes lasting more than 120us will definitely be recognised. There is now a latency of up to 180us before changes n the input are seen by RRF.
- [Duet 3 EXP1HCL] If the linear part of a linear composite encoder has high backlash, this is now reported as a warning instead of an error

## Bug fixes since beta.4:
- Code 7 motion errors occurred rarely [1076](https://github.com/Duet3D/RepRapFirmware/issues/1076)
- Mainboards used as expansion boards didn't work reliably in any previous 3.6 beta release [1081](https://github.com/Duet3D/RepRapFirmware/issues/1081)
- When M555 was used to change the emulation mode it always set it to RepRapFirmware (new bug in 3.6.0-beta.4)
- In SBC mode some types of error when evaluating expressions did not provoke an error message 

RepRapFirmware 3.6.0-beta.4
===========================

## Upgrade notes since beta.3:
- Support for the HTTP rr_status and rr_config calls has been removed. Support for M408 with S parameter other than 0 and 1 has been removed. These functions have been deprecated for a long time. For the time being, M408 with S=0 and S=1 is still supported for the benefit of users with very old PanelDue displays; however it is likely that we will need to remove this support too in future in order to free up flash memory space for other features.

## New features since beta.3
- The M205 jerk settings are now included in the resurrect.g file, see [971](https://github.com/Duet3D/RepRapFirmware/issues/971)
- Additional information is output when a movement error causes motion to be halted
- Expressions can now use new functions take, drop and find
- Indexing into strings to retrieve individual characters is now supported
- Minimum input shaping frequency has been reduced to 4Hz for all boards
- [Duet 3] Experimental support for using supported scanning inductive Z probes (i.e. Duet3D Scanning Z Probe and TOOL1RR tool board) in touch mode is available. This support is enabled using the new M558.3 command. See https://docs.duet3d.com/en/User_manual/Tuning/scanning_z_probe_calibration#using-the-szp-in-touch-mode-to-set-z-height. Use it with caution!
- [Duet 3] When a main board is used as an expansion board, M122 B# for that board returns the same data that it would as a normal main board, less any parts not relevant to expansion mode operation

## Bug fixes since beta.3
- When movement stopped the net number of microsteps sent to an axis driver might be one less than the expected number, leaving the outstanding microstep to be carried forwards and added to or subtracted from the next move
- When a 12864 display was attached, in the menu system jogging buttons for axes other than X, Y, Z would not work (old bug also in 3.5.x)
- When an axis was homed with a tool selected, the reported positions of extruders used by that tool were corrupted (new bug in beta3)
- Under rare conditions the movement system halted with a Code 2 error message
- [Duet 2] If the last movement command in file resume.g included extrusion, that extrusion was repeated (perhaps at a different speed) after resume.g completed
- [Duet 2 Ethernet] On startup the firmware might fail to respond to network requests, and a M122 command sent from USB would cause a reset after 20 seconds
- [Duet 2] When a lot of output data was requested (for example, sending multiple M122 commands in the same line) the system might run out of buffers and become deadlocked, resulting in a network disconnection
- [Duet 3] Stall detection using motors on expansion boards worked when using M574 mode S3, but mode S4 behaved the same as S3 instead of stopping each motor individually as it stalled
- [Duet 3 MB6XD] At high step rates the intervals between step pulses might be shorter than the requested value and adjacent step pulses might merge, leading to lost steps
- [Duet 3 Mini] When configured as an expansion board, stall endstops only worked on drivers 0, 2 and 5
- [Duet 3 TOOL1RR] The reported value of the minimum stallGuard load register was sometimes incorrect
- [Duet 3 EXP1HCL] [Motor M23CL] Torque mode did not work if the driver was not already enabled

RepRapFirmware 3.6.0-beta.3
===========================

## Upgrade notes:
- If you use a PanelDue running version 3.x firmware then you will need to upgrade it to firmware 3.5.1 or later. This is because some floating point values in the object model returned by M409 and HTTP call rr_model are now expressed using exponential format, which older versions of PanelDueFirmware don't handle. Likewise the JSON parser in any external program that reads the object model must be able to understand exponential format. 
- The indentation of comment lines in meta GCode is no longer significant. This could cause the meaning of a sequence of commands to change, if a comment line was indented less than the previous command and the macro relied on that signifying the end of a block.
- Some fields have been removed from the M408 status response, in particular the names of tools, fans and temperature sensors. Note, M408 has been deprecated for some time. PanelDueFirmware prior to version 3.0 uses M408 but should be unaffected because it doesn't need the removed fields.
- If you are using stall homing, please test it after upgrading to this release. In this version, a homing move that uses stall endstops will be cancelled and an error message generated if the movement speed is too low (also if it is too high when using TMC2209 or TMC2240 drivers) for stall detection to be definitely feasible. There are small speed ranges that will be rejected by this release but may in practice have worked using previous firmware versions.

## New features
- M291 now supports parameter J2. See https://docs.duet3d.com/en/User_manual/Reference/Gcodes#m291-display-message-and-optionally-wait-for-response.
- The maximum length of a fan name has been increased to 50 and the name is now stored on the heap, see [#743](https://github.com/Duet3D/RepRapFirmware/issues/743)
- The maximum length of a tool name has been increased to 50 and the name is now stored on the heap
- The maximum length of a sensor name has been increased to 50 and the name is now stored on the heap
- G69 now sets the rotation centre coordinates to zero
- M38 has been reinstated, however in order to use less program memory than before it now returns the CRC32 of the specified file instead of the SHA1 hash
- M409 and HTTP request rr_model support new flag `p` which causes them not to return fields that PanelDue does not need, thereby shortening the response
- When stall detection is used to feed filament until it reaches the hot end using a G1 H1 E move, the acceleration is reduced to the E value specified by M201.1. This makes it easier to use stall detection to feed filament when the extruder drive motor runs at high speed or has high inertia.
- If a step timing error occurs then additional debug information is provided
- if a step timing error occurs resulting in motion being halted then all heaters are turned off, however GCode commands can turn them on again
- [Duet 3] The vetting of G1 H1/3/4 moves that rely on stall detection by TMC2209 or TMC2240 drivers now includes a check that the move is not too fast for stall detection to work
- [Duet 3] New command M260.4 added to support communication with RS485 devices (e.g. spindle drivers) that don't properly support the Modbus RTU specification
- [Duet 3] Stall endstops for motors driven from CAN-connected expansion/tool boards are now supported. Note this is not yet working on Duet 3 Mini boards used as expansion boards.
- [Duet 3] The Duet3D high resolution ADC sensor daughter board is supported on Duet 3 main boards and Expansion 3HC (sensor types ads131.chan0.u, ads131.chan0.b and ads131.chan1)
- [Duet 3 MB6HC] [Duet 3 MB6XD] The maximum number of CAN-connected expansion/tool boards has been increased to 30

## Object model changes
- On WiFi-equipped boards field `rssi` has been added to the WiFi interface object in the object model, however it will read zero unless you use WiFi firmware 2.2.1 or later. Field `signal` which was previous available in SBC mode only is deprecated.
- A LinearAnalog sensor or high resolution ADC sensor (see under New Features) connected to the main board now has additional object model fields ```lowReading``` and ```highReading```.

## Bug fixes:
- Scanning Z probes did not work in beta 2 because only the first point in each row scanned was stored
- The object height computed by RRF in beta 2 (displayed in DWC and by M36) was calculated incorrectly for some files
- In SBC mode some object model fields relating to expansion boards could not be retrieved, see [#1059](https://github.com/Duet3D/RepRapFirmware/issues/1059)
- The machine coordinates reported in the object model by all previous 3.6beta releases were the physical coordinates after applying bed compensation and axis skew compensation. This has been changed to report the coordinates before bed and skew compensation as in earlier RRF versions.
- Some movement commands were executed incorrectly under some circumstances, in particular on CoreXY machines
- A G69 command did not notify DWC/DSF about the change to the rotation value in the object model
- A M592 command did not notify DWC/DSF about changes to nonlinear extrusion coefficients
- A M569.7 command with no string after the C parameter or no number after the S parameter would reset the board
- When executing meta GCode commands the indentation of comments was significant, so adding a comment that was not indented at least as much as the previous line could be treated as indicating the end of the block [#860](https://github.com/Duet3D/RepRapFirmware/issues/860). The indentation of lines beginning with semicolon is no longer significant.
- Very slow G0 and G1 commands that would take longer than about 45 minutes to execute (a little less on Duet 2) were not executed properly. RRF now breaks up long slow moves into segments with duration no longer than 10 minutes each. [#904](https://github.com/Duet3D/RepRapFirmware/issues/904).
- In SBC mode the IDs of drivers on CAN-connected boards were not passed to DSF correctly (existing bug also present in 3.5.x)
- [Duet 2] On a delta printer the move back to the print when resuming after a pause was not segmented, causing the effector to dip (new bug in 3.6)
- [Duet 3] If a CAN-connected board was capable of driving LEDs using DMA or another technique that didn't require motion to be stopped, motion was stopped nevertheless for the second and subsequent M150 commands sent to that strip (existing bug also present in 3.5.x)
- [Duet 3] Under certain conditions, loss of time sync between expansion boards and the main board occurred for short periods, leading to lost motion on the expansion board (new bug in 3.6 alpha/beta)
- [Duet 3] If M906 was used to change the idle current % when the drivers are already idle then the normal operating current of any drives on CAN-connected expansion boards (including main boards used as expansion boards) was set to the idle current, instead of the idle current being updated (existing bug also present in 3.5.x)
- [Duet 3] The M915 F parameter was not processed when the command referred to a driver on a CAN-connected expansion/tool board (existing bug also present in 3.5.x)
- [Duet 3 Mini] M122 P1 checked the SD card speed against an incorrect value (existing bug also present in 3.5.x)
- [Duet 3 TOOL1LC] Some tool boards reported temperature readings 10 to 20C lower than they should for thermistors connected to TEMP0 (new bug in 3.6 beta 2)

RepRapFirmware 3.6.0-beta.2
===========================

## Upgrade notes (breaking changes since beta 1):
- Jerk limits set using M566 (or the default jerk limits if M566 has never been used) can no longer be exceeded by a subsequent M205 command. See under "New features and behaviour changes". In config.g you should use M566 to set the maximum jerk values that the machine can use reliably. You may also set default values using M205 if you want these to be lower.

## New features and behaviour changes since beta 1:
- In previous firmware versions, M566 and M205 both adjusted a single set of jerk limits with the only difference being the units that were provided (mm/min for M566 and mm/sec for M205). In this release, RRF maintains separate machine jerk limits and jerk limits for the current job. M566 sets both jerk limits, whereas M205 sets only the jerk limits for the current job. The current job jerk limits are constrained to be no higher than the machine jerk limits. This allows slicers to user M205 to change the allowed jerk without exceeding machine limits.
- The header and footer of a job file may now contain comments of the form `;customInfo <key>=<value>` where `<key>` is an identifier and `<value>` is an expression. Such comments will result in the specified key-value pairs being added to the object model under `job.file.customInfo`. In SBC mode they are also returned as additional information in the rr_fileinfo response.
- When stall detect endstops are configured, G1 H1/H3/H4 moves are vetted to ensure that stall detection has been configured and suitable parameters and movement speed have been selected to make stall detection possible; otherwise the move is abandoned and an error message generated.
- M309 has new T and A parameters to set heater feedforward temperature increase and feedforward advance time.
- M906 has a new T parameter to set the motor idle timeout. Use of M84 to set idle timeout is deprecated.
- M950 with R parameter: a new parameter T has been added to specify the type of spindle control. T0 (default) = enable/direction inputs, T1 = forward/reverse inputs.
- M950 with just R parameter now reports on that spindle.
- Tool heater feedforward based on extrusion rate now works on heaters attached to CAN-connected expansion and tool boards

## Object model changes:
- Field move.axes[].printingJerk is added
- Field move.extruders[].printingJerk is added
- Field spindles[].type is added
- Field tools[].feedForward[] is replaced by feedForwardPwm[]. Field feedForward[] is still available but it flagged obsolete.
- Field tools[].feedForwardAdvance is added (time advance for applying feedforward in milliseconds)
- Field tools[].feedForwardTemp[] is added (temperature increase per mm/dec extrusion speed)

## Internal changes:
- The mechanism used to create new sensors according to the type names specified in M308 commands has been changed, to make adding new sensor types easier.
- Scanning job files for relevant information has been rewritten and is faster than in previous releases.

## Bug fixes since beta 1:
- Incorrect Z movement could occur if a Z move or G30 was commanded immediately after bed tramming was commanded by G30 with S parameter (new bug in 3.6.0 alpha and beta 1 builds).
- Sending M122 P104 with invalid S parameter would reset the board with reset reason "Terminate called" (bug also present in 3.5.3 and earlier)
- Sending M500 with invalid P parameter would reset the board with reset reason "Terminate called" (bug also present in 3.5.3 and earlier)
- Using a 12864 display to attempt to set a heater temperature higher than the maximum allowed for that heater would reset the board with reset reason "Terminate called" (bug also present in 3.5.3 and earlier)
- If M5 was used with no P parameter and no current tool with an associated spindle, unconfigured spindles were sets to state 'stopped' causing them to appear in DWC (bug also present in 3.5.x).
- Fixed support for M99 in SBC mode (bug also present in 3.5.x)
- Heater feedforward with fan speed changes did not work if a P parameter was used in the M106 command to change the fan speed (issue 1054)
- Tool heater feedforward based on extrusion rate is working again
- [Duet 2 Ethernet] If MDNS was used on the network then memory on the network stack may have been corrupted. The effects of this are not known (bug also present in 3.5.3 and earlier).
- [EXP3HC] If a current loop SPI daughterboard was attached to a EXP3HC board then the M308 parameters were not correctly processed (bug also present in 3.5.3 and earlier.
- [EXP1HCL] [M23CL] If a M569.7 command to configure the brake port was issued after the associated driver has already been enabled, then PWM may not have been applied to the brake solenoid, instead the full voltage may have been applied.

RepRapFirmware 3.6.0-beta.1
===========================

Upgrade notes (breaking changes since 3.5.3):
- Tool changers and similar machines: when input shaping is used, there is a slight overlap between successive movement commands. This can cause problems if one of the moves performs a tool lock or unlock operation. For example, if the preceding move lines the tool up with the pickup head then that move may not be complete when the move to engage the lock commences. Therefore you should either disable input shaping before performing these sequences of moves, or use M400 before and after every movement command that controls a tool locking motor.
- Delta kinematics now uses segmentation. The default segmentation parameters (max 100 segments/second, minimum segment length 0.2mm) should be suitable for most delta printers.
- When input shaping is used, pressure advance may need to be reduced compared to 3.5.x firmware
- When using input shaping with custom times and amplitudes, the corresponding parameters of the M593 command have been changed.
- [Duet 3 MB6HC] [Duet 3 MB6XD] [Duet 3 Mini] When using a terminal emulator to communicate with the USB port, the terminal emulator must raise the virtual DTR line, otherwise RRF will not transmit data. This applies to YAT in particular.
- [Duet Maestro] is no longer supported because the MCU on that board does not have floating point hardware.

Known issues:
- If certain movement error conditions are detected, the machine will halt and a diagnostic message will be generated. This is to reduce the possibility of damage to the machine due to e.g. movement out of limits, or attempted movement too fast for the mechanics to execute. These conditions are rare in this release and if/when they occur, additional debug information is printed to the console. Please report any such messages including the debug information. You will need to restart the Duet to enable motion again and you will lose the print.
- If a sequence of G30 probes is used to tram the bed by adjusting bed leadscrews individually and a Z move is commanded after final G30 command with S parameter, incorrect Z motion may result. Workaround: use a G4 delay command after the final G30 command with S parameter, with the G4 delay being long enough for the bed tramming adjustment to complete.
- Heater feedforward does not work.
- [EXP1HCL] [M23CL] If a M569.7 command to configure the brake port is issued after the associated driver has already been enabled, then PWM may not be applied to the brake solenoid, instead the full voltage is applied. This bug has been reproduced on the EXP1HCL but has not been confirmed on the M23CL.

New features and behaviour changes since 3.5.3:
- The input shaping algorithm has been changed. The new algorithm is similar to the one used by Klipper firmware. Compared to the algorithm used in RRF 3.5.x it has the advantage that it can be (and is) applied to any type of move, including short segmented moves. The disadvantage that it introduces artefacts at direction changes (a process which the Klipper documentation optimistically calls "smoothing").
- When configuring custom input shaping using M593 the meaning of the H and T parameters is changed. See [this documentation](https://docs.duet3d.com/en/User_manual/Reference/Gcodes#m593-configure-input-shaping).
- The M593 L parameter no longer serves any purpose so it is ignored.
- G38 F parameter is implemented.
- In the M122 report the driver status report is now in the Move section instead of the Platform section
- M115 is now executed when a file is being simulated instead of being ignored
- M300 now accepts a C parameter to allow any PWM-capable port to be used for the buzzer
- M260.2 and M261.2 (UART read/write) are now supported
- [Duet 3] M260.1 and M261.1 (Modbus RTU read/write) are supported.
- [Duet 3] MQTT is now supported on Ethernet interfaces as well as on WiFi interfaces
- [Duet 3 MB6HC] [Duet 3 MB6XD] M260.3 is supported
- [Duet 3 MB6HC] Drivers can be switched into phase stepping mode. See the new M970 command.
- [Duet 3 MB6HC] [Duet 3 EXP3HC] [Duet 3 EXP1HCL] M569 has a new U parameter which allows the stepper driver current scaling factor to be adjusted. This may allow the motors to run more quietly in some situations.
- [Duet 3 Mini] The M122 report has been shortened a little by removing information that is no longer useful
- [Duet 3 Mini] Increased available RAM especially when in WiFi and SBC modes
- [Duet 3 MB6HC] [Duet 3 MB6XD] Increased available RAM by about 16kb 
- [Duet 3 EXP1XD] Virtual pin override.step is available. When a GpOut port is attached to this pin, writing 1 to that port using M42 will set the STEP+ output high and the STEP- output low. Writing 0 to it will allow normal step pulse generation.

Object model changes since 3.5.3:
- Field sensors.filamentMonitors[].position is added for magnetic, laser and pulsed filament monitors
- Field move.shaping.delays is added
- Field move.shaping.durations is removed
- Field move.shaping.reductionLimit is removed

Bug fixes since 3.5.3:
- In the object model the machine position of axes controlled by CAN-connected drivers is now updated about every 100ms instead of only at the end of each move ([issue 922](https://github.com/Duet3D/RepRapFirmware/issues/922))

RepRapFirmware 3.6.0-alpha.5+1 (main board), -alpha.5 (expansion boards)
======================================================================

Upgrade notes for users coming from 3.5.2: as for 3.6.0-alpha.4 (see below)

Bug fixes since 3.6.0-alpha.4+3:
- A cause of Code 3 step error resets has been fixed
- Acceleration and deceleration segments were not executed correctly on 3HC, TOOL1RR, 1HCL and M23CL expansion boards
- After a homing move was triggered by an endstop activating there was a short delay before further motion resumed
- The XY positioning move of a G30 command with P parameter was not segmented as it should be, which could result in incorrect movement on delta printers (fixed in the -alpha.5+1 main board binaries)

Known confirmed issues:
- When a homing move is terminated and some or all of the motor driver(s) concerned are on CAN-connected expansion boards, there is a slight delay before the CAN-connected drivers are stopped, and then the motors are commanded to revert to the correct position. This delay is longer than it was in 3.5.x so the reversion move is larger and may manifest itself as a jolt.

RepRapFirmware 3.6.0-alpha.4+3
==============================

Upgrade notes for users coming from 3.5.2: as for 3.6.0-alpha.4 (see below)

Upgrade notes for users coming from earlier 3.6.0 releases:
- Input shaping is now enabled on TOOL1LC and EXP1XD boards. A side-effect of this is that if you are using input shaping and you drive an extruder from a 1LC or 1XD board, you may need to increase pressure advance.

New features since 3.6.0-alpha.4:
- Input shaping is now enabled on TOOL1LC and EXP1XD boards
- Hiccup insertion is synchronised between main and expansion/tool boards
- Interrupt latency is reduced (thanks Andy S for the suggestion that made this possible)
- M260.1 now supports writing to Modbus coils, and M261.1 supports reading coils and digital inputs
- M260 and M260.1 commands now accept string input (S parameter) as an alternative to an array of numbers (B parameter)
- M261 and M261.1 commands now support the V parameter
- M260.2 and M261.2 are now supported
- M260.3 is supported on 6HC and 6XD boards

Bug fixes since 3.6.0-alpha.4:
- Magnetic/laser/pulsed Filament monitors attached to tool/expansion boards didn't register any commanded extrusion, so didn't work

RepRapFirmware 3.6.0-alpha.4
============================

Upgrade notes for users coming from 3.5.2:
- Tool changers and similar machines: when input shaping is used, there is a slight overlap between successive movement commands. This can cause problems if one of the moves performs a tool lock or unlock operation. For example, if the preceding move lines the tool up with the pickup head then that move may not be complete when the move to engage the lock commences. Therefore you should either disable input shaping before performing these sequences of moves, or you should use M400 before and after every movement  command that controls a tool locking motor.
- [Duet Maestro] is no longer supported because the MCU on that board does not have floating point hardware.
- The RAM usage of this release may be higher than 3.5.2 especially when the more advanced forms of input shaping are used. If the system runs out of RAM during a print it will reset and a subsequent M122 report will show that the cause was an OutOfMemory error. This is most likely to be an issue in Duet 2 and in Duet 3 Mini Ethernet standalone configurations having many tools or many global variables.
- If certain movement error conditions are detected, the machine will halt and a diagnostic message will be generated. This is to reduce the possibility of damage to the machine due to e.g. movement out of limits, or attempted movement too fast for the mechanics to execute. Please report any such messages. You will need to restart the Duet to enable motion again and you will lose the print.
- Delta kinematics now uses segmentation. The default segmentation parameters (max 100 segments/second, minimum segment length 0.2mm) should be suitable for most delta printers.
- When input shaping is used, pressure advance may need to be reduced compared to 3.5.2

Limitations and known issues:
- If the main board introduces hiccups then the expansion board(s) will not be aware of this; so if the main board introduces more than a few hiccups then the expansion board motion will get ahead of it. Likewise, hiccups introduced by expansion boards are not yet reported to the main board and may cause sync issues. You can see the cumulative hiccup time in the M122 reports. Values below 1ms are unlikely to cause noticeable problems.

New features since 3.6.0-alpha.2:
- Binaries for tool boards and expansion boards are provided, except for the closed loop boards (EXP1HCL and M23CL)
- [Duet 3] M260.1 and M261.1 commands for Modbus RTU register read/write are supported, however the V parameter of M261.1 is not yet supported

New features since 3.5.2:
- Input shaping is now applied to all moves including very short ones, without reducing print speed
- M115 is now executed when a file is being simulated instead of being ignored
- M300 now accepts a C parameter to allow any PWM-capable port to be used for the buzzer

Bug fixes (bugs in 3.6.0-alpha.2):
- Bed tramming moves (initiated by G32 probing sequences) moved all Z motors in the same direction, instead of in the required directions
- Scanning Z probes did not work
- The positions of extruders driven by CAN-connected tool/expansion boards were not updated in the object model
- The positions of axes driven by CAN-connected expansion boards were not updated smoothly in the object model. Typically the reported position jumped to the position at the end of the current move segment too early.
- When a directly-connected filament monitor was used a spurious filament error was raised when starting a print after completing the previous print
- Homing didn't always work properly when an axis had multiple motors with independent endstop switches, depending on which switch triggered first and whether either switch was already triggered at the start of the homing move
- When the X and Y motors of a CoreXY machine were driven from a CAN-connected expansion board a very rapid movement was commanded after the endstop switch triggered, typically causing the motors to squeal

Bug fixes (bugs also in 3.5.2):
- On main boards that support motor brake PWM (e.g. 6HC, 6XD) using M17 to disable the motor didn't re-engage the brake (issue 1023,)
- A main board used as an expansion board didn't use the idle current percentage commanded by the main board (issue 1019, fix not tested yet)
- It was not possible to use the same name for both a variable and a macro parameter (issue 1003)
- In some contexts, using the # operator to take the length of an array within an array didn't work and the inner array was returned (issue 1020)
- If the # operator was used to take the length of an array within an array in an unevaluated context (e.g. in a ternary operator) a spurious parsing error could be raised (issue 1021)
- When sending MQTT messages a crash might occur if the 'will' message had not been configured
- [Duet + SBC] When a numeric parameter was expected but a string parameter was provided, the value defaulted to 0 instead of an error being raised (issue 1022)
- Fixed crash when creating a variable from a nested Object Model array (issue 1029)
- [Duet 3 MB6HC] [Duet 3 MB6XD] An attempt to send a MQTT message resulted in a crash if the WILL message had not been set

RepRapFirmware 3.6.0-alpha.2
============================

Upgrade notes for users coming from 3.5.2: 
- Only main board firmware is provided. CAN-connected expansion boards running firmware 3.5.2 will interoperate with this release with the limitations listed below. Duet Web Control 3.5.2 will work with this release but it will warn you of incompatible software versions. WiFi firmware 2.1.0 is compatible with this release.
- [Duet Maestro] is no longer supported because the MCU on that board does not have floating point hardware.
- The RAM usage of this release is higher than 3.5.2 especially when the more advanced forms of input shaping are used. If the system runs out of RAM during a print it will reset and a subsequent M122 report will show that the cause was an OutOfMemory error. This is most likely to be an issue in Duet 2 and in Duet 3 Mini Ethernet standalone configurations having many tools or many global variables.
- If certain movement error conditions are detected, the machine will halt and a diagnostic message will be generated. This is to reduce the possibility of damage to the machine due to e.g. movement out of limits, or attempted movement too fast for the mechanics to execute. Please report any such messages. You will need to restart the Duet to enable motion again and you will lose the print.
- Delta kinematics now uses segmentation. The default segmentation parameters (max 100 segments/second, minimum segment length 0.2mm) should be suitable for most delta printers.

Limitations:
- Input shaping will not be applied to any motion controlled by expansion boards; therefore the motors controlling X and Y must be driven by the main board.
- If the main board introduces hiccups then the expansion board(s) will not be aware of this; so if the main board introduces more than a few hiccups then the expansion board motion will get ahead of it. You can see the cumulative hiccup time in the main board M122 report. Values below 0.1ms are unlikely to cause noticeable problems.
- Watch out for very small layer shifts, which may occur due to floating point rounding error. We have not seen these in our test prints, however they may be noticeable in some prints.

New features and behaviour changes since alpha.1:
- Move segments now use less RAM, making it less likely that the machine will run out of RAM
- When a step error occurs the step error type is reported even if debugging has not been enabled
- M300 now accepts a C parameter to allow any PWM-capable port to be used for the buzzer
- [Duet 3 Mini] The M122 report has been shortened a little by removing information that is no longer useful
- [Duet 3 Mini] Increased available RAM especially when in WiFi and SBC modes
- [Duet 3 MB6HC] [Duet 3 MB6XD] Increased available RAM by about 16kb 

Bug fixes (bugs introduced in 3.6.0-alpha.1):
- Filament monitors connected to the main board didn't function (this was a documented limitation of 3.6.0-alpha.1)
- At least one cause of step error halts has been fixed
- After calibrating a delta printer the Z=0 position was incorrect until the machine was homed again
- Simulating a file didn't work
- If an axis used multiple motors each with its own endstop, after homing it the motor(s) that stopped early remained disabled

Bug fixes (bugs also in 3.5.2):
- In SBC mode, when a numeric parameter was expected but a string parameter was provided, the value defaulted to 0 instead of an error being raised (issue 1022, fix not tested yet)
- On main boards that support motor brake PWM (e.g. 6HC, 6XD) using M17 to disable the motor didn't re-engage the brake (issue 1023,)
- A main board used as an expansion board didn't use the idle current percentage commanded by the main board (issue 1019, fix not tested yet)

RepRapFirmware 3.6.0-alpha.1
============================

Upgrade notes:
- This firmware is **experimental**, for testing the new input shaping algorithm only.
- Only main board firmware is provided. CAN-connected expansion boards running firmware 3.5.2 will interoperate with this release with the limitations listed below. Duet Web Control 3.5.2 will work with this release but it will warn you of incompatible software versions. WiFi firmware 2.1.0 is compatible with this release.
- Duet Maestro is no longer supported. The MCU on that board does not have floating point hardware.
- The RAM usage of this release is higher than 3.5.2 especially when the more advanced forms of input shaping are used. If the system runs out of RAM during a print it will reset and a subsequent M122 report will show that the cause was an OutOfMemory error. This is likely to be a particular problem in Duet 2 standalone configurations. It may also be an issue on Duet 3 Mini especially in configurations that use segmented kinematics.
- If certain movement error conditions are detected, the machine will halt and a diagnostic message will be generated. This is to reduce the possibility of damage to the machine due to e.g. movement out of limits, or attempted movement too fast for the mechanics to execute. Please report any such messages. You will need to restart the Duet to enable motion again.
- Debug output may be sent to the USB port under some conditions. If the USB port is connected to a PC but the PC is not running terminal emulation software to receive the output, this may result in a "Stuck in spin loop" or "Heat task stuck" reset.
- Delta kinematics now uses segmentation. The default segmentation parameters (max 100 segments/second, minimum segment length 0.2mm) should be suitable for most delta printers.

Limitations (to be resolved in future releases):
- Input shaping will not be applied to any motion controlled by expansion boards; therefore the motors controlling X and Y must be driven by the main board.
- If the main board introduces hiccups then the expansion board(s) will not be aware of this; so if the main board introduces more than a few hiccups then the expansion board motion will get ahead of it. You can see the cumulative hiccup time in the main board M122 report. Values below 0.1ms are unlikely to cause noticeable problems.
- Filament monitors connected to the main board will not work. You will need to disable any such filament monitors to avoid getting spurious filament errors.
- Delta printers: it has been observed that after homing and running auto calibration (G32) once the Z=0 position is slightly incorrect. Homing and running G32 again before printing appears to resolve the issue.
- Watch out for very small layer shifts, which may occur due to floating point rounding error. We have not seen these in our test prints, however they may be noticeable in some prints.

New features and behaviour changes:
- The input shaping algorithm has been changed. The new algorithm is similar to the one used by Klipper firmware. Compared to the algorithm used in RRF 3.5.x it has the advantage that it can be (and is) applied to any type of move, including short segmented moves. The disadvantage that it introduces artefacts at direction changes (a process which the Klipper documentation optimistically calls "smoothing").
- When configuring custom input shaping using M593 the meaning of the H and T parameters is changed. See [this documentation](https://docs.duet3d.com/en/User_manual/Reference/Gcodes#m593-configure-input-shaping).
- The M593 L parameter no longer serves any purpose so it is ignored.
- In the M122 report the driver status report is now in the Move section instead of the Platform section
- In the object model the machine position of axes controlled by CAN-connected drivers is now updated about every 100ms instead of only at the end of each move ([issue 922](https://github.com/Duet3D/RepRapFirmware/issues/922))

Bug fixes since 3.5.2: none.

RepRapFirmware 3.5.0-beta.4
===========================

Upgrade notes:
- LED strips must now be created using M950 with E parameter. M150 commands can specify the strip number using the new E parameter. M150 X and Q parameters are no longer supported.
- M116 without parameters only waits for slow heaters (beds, chambers) and for the selected tool heaters of the current tool (if any) assigned to the current motion system. In previous versions, M116 waited for all heaters to reach their target temperatures
- [Duet 2] Hangprinter kinematics are no longer supported in the standard build of Duet2CombinedFirmware because of lack of flash memory space

New features and behaviour changes:
- M116/M190/M191 are now handled by all file readers
- Up to 5 LED strips can now be configured on most main boards (see Upgrade Notes)
- Expansion boards and main boards used as expansion boards can support LED strips
- Expression parser now supports ceil(x) function
- pow(x, x) now returns an integer if a is an integer, b is a non-negative integer and the result fits in an integer
- The timeout before resetting the processor if the heater control task fails to run has been reduced from 20 to 4 seconds
- HTTP session keys are now supported in standalone mode to support multiple sessions from a single IP address. See the amended [rr_connect](https://github.com/Duet3D/RepRapFirmware/wiki/HTTP-requests#get-rr_connect) docs for further information
- Reinstated implicit repetition of a previous G2/G3 command in CNC and laser mode when the line doesn't start with G, M or T and the first letter is instead an axis name
- Driver stall events on main boards are no longer disabled when not printing from SD card
- The minimum arc segment length has been reduced from 0.1mm to 0.02mm
- Fans can now be un-configured by using M950 F# C"nil" where # is the fan number
- WiFi-enabled boards now support some WPA2-Enterprise experimentally. Duet 2 and Duet 3 Mini boards support modes EAP_PEAP_MSCHAPV2 and EAP_TTLS_MSCHAPV2. Duet 3 MB6HC with the optional WiFi module supports those modes and also EAP_TLS. DuetWiFiServer 2.1beta4 must be installed on the WiFi module to enable this support.
- [Duet 2] Pins "connlcd.5", "connlcd.6", "connlcd.7", and "connlcd.8", "connlcd.9" and "connlcd.10" are now available for GPIO if no display is connected to connlcd and they are not being used to support additional stepper drivers
- [Duet 3] When a CAN-connected expansion board has registered its presence with the main board, if the main board stops receiving status messages from the expansion board then an event of type expansion-timeout is raised; or if the expansion board sends a new announce message (indicating that it has reset) an event of type expansion-reconnect is raised.
- [Duet 3] Expansion and tool boards can now generate debug output, which is relayed to the DWC console
- [Duet 3] Increased maximum number of general purpose outputs from 32 to 64
- [Duet 3] Increased maximum number of general purpose inputs from 32 to 56
- [Duet 3] Increased maximum number of fans from 20 to 32
- [Duet 3 Mini] Pins spi.cs1 and spi.cs2 now support interrupts and can be used as inputs. In particular, this allows an accelerometer INT output to be connected to one of these pins.
- [Duet 3 Mini] [Duet 3 EXP3HC] [Duet 3 TOOL1LC] [Duet 3 EXP1XD] [Duet 3 EXP1HCL] The generation of interrupts from input pins is now deglitched using a 1MHz clock instead of a 120MHz or 48MHz clock, to better suppress short glitches
- [Duet Maestro] Neopixel LED strips are now supported in principle, however this has not been tested. Note, most Neopixel strips require a 5V control signal, whereas the Maestro only provides 3.3V.
- [EXP1HCL] [M23CL] Changes to the closed loop algorithm reduce motor noise in closed loop mode
- [EXP1HCL] [M23CL] Added acceleration feedforward term to closed loop PID parameters and M569.1
- [EXP1HCL] [M23CL] Added an experimental Assisted Open Loop mode

Object model changes:
- The following fields have been removed (they have been flagged 'obsolete' since version 3.3):
  - sensors[].probes[].speed (use sensors[].probes[].speeds[1] instead)
  - sensors[].probes[].temperatureCoefficient (use sensors[].probes[].temperatureCoefficients[0] instead)
  - move.compensation.probeGrid.{axis0, axis1, xMin, yMin, xMax, yMax, xSpacing, ySpacing} (use axes[], mins[], maxs[], spacings[] instead)
- Added limits.portsPerHeater
- Added limits.ledStrips
- Added sensors[].probes[].{calibA, calibB, isCalibrated} for scanning Z probes only
- Added heat.heaters[].monitors[].sensor
- Added ledStrips[] and seqs.ledStrips
- Removed boards[0].directDisplay.{pulsesPerClick, spiFreq, typeName}
- Added boards[0].directDisplay.encoder with field pulsesPerClick
- Added boards[0].directDisplay.screen with fields {contrast, controller, height, spiFreq, width}. For ST7267 displays there are additional fields {resistorRatio, colourBits}.
- Added network.interfaces[].ssid which is the name of the access point that the wifi module is connected to. Only present when the interface is a WiFi interface and it is connected.
- Field network.interfaces[].mac is no longer populated if the interface is a WiFi interface and it is disabled. In previous firmware versions, incorrect data was returned when the WiFi module had not been enabled.
- Fields boards[0].directDisplay.{pulsesPerClick, spiFreq, typeName} are removed. They are replaced by boards[0].directDisplay.encoder.pulsesPerClick and boards[0].directDisplay.screen.{colourBits, controller, height, spiFreq, width}.
- Added network.interfaces[].ssid when the interface is WiFi

Bug fixes:
- If a print was paused when the speed factor was not 100% then when the print was resumed, the speed factor was applied again until a G0/1/2/3 command with F parameter was executed
- Extruders sometimes extruded when they should retract and vice versa (new bug in 3.5.0-beta.3)
- Some prints exhibited sections of missing extrusion, especially when the extruder was driven from a tool board (new bug in 3.5.0-beta.3)
- DHT sensor support didn't work
- G2/G3 moves for which the complete circle would infringe and keepout zone sometimes caused an assertion failure leading to a reset
- "echo tools" return an incorrect string
- M669 behaved unexpectedly when more matrix columns than configured axes were supplied
- Using N{expression} in a 12864 display menu file didn't work
- Error handling for array indices in `set` command was missing in SBC mode leading to potential unexpected resets
- It was not possible to use extruder stall detection for filament loading
- [Duet 3 6HC] [Duet 3 Mini] MDNS name lookup didn't work from some Mac and Linux PCs
- [Duet 3 MB6HC] When the optional WiFi module was installed, command M552 I1 S1 in config.g often failed to enable it, even though it worked when sent manually
- [EXP1XD] [EXP1HCL] [EXP3HC] TOOL1LC] [M23CL] The number of out-of-sequence motion commands received was reported incorrectly by M122 (new bug in 3.5.0-beta.3)
- [Duet 3 MB6HC] [Duet 3 MB6XD] [Duet 3 Mini Ethernet] Fixed mDNS support
- [Duet 3 MB6HC] [Duet 3 MB6XD] [Duet 2] [Duet Maestro] On the PWM peripheral, PWM frequencies down to 1Hz are supported again

RepRapFirmware 3.5.0-beta.3
===========================

Breaking changes since 3.5beta2:
- Object model field move.workspaceNumber has been removed (this field has been flagged obsolete since RRF 3.3)
- Expansion board firmware must also be updated to 3.5.0beta3 otherwise motors connected to expansion boards will not work
- If you are running version 2.x WiFi module firmware then you must update it to version 2.1beta4

New features and behaviour changes:
- M3 M4 and M5 commands are now supported in FDM mode (previously they were supported in CNC mode and M3 was supported in laser mode)
- M122 now includes the connected channel number in the WiFi section when running version 2.x WiFi firmware
- M472 (delete file or folder, optionally recursively) has been added
- M558 supports new Z probe type 11 (scanning analog probe), however implementation is incomplete and dummy data is recorded
- M574 with no parameters no longer waits for movement to stop before reporting on the endstops
- M587.2 report now includes the channel number and MAC address of each access point found
- M587.2 report in JSON format: the rssi value is now reported as an integer instead of a string
- M599 with any axis parameters now removes all unmentioned axes from the keepout zone definition
- Input shaping is now supported on axes driven by CAN-connected expansion boards
- When input shaping is used, extruder motion is now synchronised to the shaped axis motion
- HTTP API call rr_delete now takes an optional "recursive=yes" parameter
- The FTP server now supports the optional directory parameter in the LIST command
- When an unexpected software reset occurs the floating point registers are now omitted from the stack trace, which makes it more useful
- When a "stuck in spin loop" or "heat task stuck" software reset occurs the stack of the stuck task is recorded instead of the stack of the currently-executing task
- In laser mode a G1 command may now have up to eight S parameters to specify the laser power at uniform intervals along the move (raster clustering) ** NOTE: this has not been tested yet **
- The maximum length of a string expression is increased from 100 to 256 characters. Filenames are still limited to 120 characters.
- Firmware version numbers now conform to Semver 2.0.0 but we are not following the Semver standard for major version number increments on breaking changes.
- [Duet 3 MB6HC] [Duet 3 MB6XD] [Duet 2] [Duet Maestro] PWM resolution when using outputs connected to the PWM peripheral is increased

Object model changes:
- Added move.keepout which is the list of keepout zones
- Removed move.workspaceNumber
- Removed directories.scans

Bug fixes:
- M3 and M4 commands to change the speed of a spindle that is not used by the active tool were sometimes ignored
- M302 P1 did not allow cold extrusion/retraction
- M587.2 did not return the correct authentication values
- M587.2 returned truncated SSIDs
- M587.2 did not always return the complete list of access points found
- M598 did not sync motion systems and only released axes owned by the currently-active motion system
- while-loops did not return to the correct loop starting position if the macro file used CRLF line endings
- Spurious filament monitor events from expansion boards were sometimes generated when RRF started

Fixes for bugs also in RRF 3.4.5:
- M28 removed leading spaces and tabs
- M669 with a S or T parameter that was not followed by a digit caused the firmware to reset
- If a G31 command had two T (temperature coefficient) parameters but the first one was zero, then G31 with no parameters or with just a K parameter did not report either of them
- If a GCode command had a bad parameter then movement might be locked (e.g. after sending M593 P"mzv" F"40") until another command was sent from the same channel
- When estimating the print time remaining based on a previous simulation, RRF did not allow for heating up time while executing M109

RepRapFirmware 3.5.0beta2
=========================

Breaking changes since 3.5beta1:
- If the min or max function was called with a single operand, in previous versions that operand was always returned regardless of its type. Calling min or max with a single operand is now allowed only if the operand is a non-empty array of numeric values, and it returns the minimum or maximum element in the array.
- Previously, unless M564 was used to ignore machine limits, all axis limits were enforced on all G0 and G1 moves. This sometimes caused a problem on the next move if an axis limit was changed when the axis coordinate was outside the new limit. Axis limits are now enforced only for those axes that were mentioned in the G0 or G1 move.
- The default maximum accelerations were very conservative by modern standards so they have been increased. Likewise the default maximum Z speed has been increased and the default Z steps/mm has been reduced. These changes will only affect you if you do not define the maximum speeds, accelerations and steps/mm for all axes using M201, M203 and M92.
- Default M201.1 values (accelerations for stall homing and Z probing moves) are now set. If you do not use the M201.1 command to change these values then acceleration during bed probing and stall homing moves may be lower than before.

New features and other changed behaviour since 3.5beta1:
- M150 with parameter F1 no longer waits for motion to stop when using a bit-banged port
- M291 messages are now queued. When a M291 command is executed the new message is added to the end of the queue, and any non-blocking messages already in the queue have their timeouts reduced to 1 second. If the queue is already full then the oldest non-blocking message is cancelled, or if there are no non-blocking messages in the queue, the oldest message is cancelled. The queue length is currently 8 messages.
- M425 backlash compensation is supported experimentally
- M500 P10 now saves the tool offsets to 3 decimal places instead of 2
- M569.7 now supports S parameter to specify the delay between engaging the brake and disabling the driver
- [Duet 3 MB6HC] [Duet 3 EXP3HC] [Duet 3 EXP1HCL] M569.7 now allows brake voltage to be selected
- [Duet 3] M599 (keepout zone) is now supported. **Important**: this has not yet been fully tested, especially for correct behaviour with G2/G3 moves.
- [Duet 3] Increased the maximum open file count from 10 to 20
- Recognises filament usage string in GCode files generated by S3D version 5
- Functions min() and max() can now be applied to a single parameter of array type
- Added function "vector(numElements, elementValue)"
- The 'set' command can now be used to change the values of individual elements of an array variable
- Added option for the echo command to append to a file without adding a terminating newline, echo >>>filename ...
- If any error messages are generated during startup when processing config.g, the first such message is saved along with its line number and made available via the object model and M122
- SPI-connected LIS3DH/LIS3DSH accelerometers are now supported experimentally on RPi Pico and other RP2040-based boards
- SPI-connected temperature sensors are now supported experimentally on RPi Pico and other RP2040-based boards
- TMC2209 drivers are now supported experimentally on RPi Pico and other RP2040-based boards
- [Duet 3] When running a job from file, 'echo', 'global' and 'set global....' commands are only executed by the currently-selected motion system
- [Duet 3 MB6HC] [Duet 3 MB6XD] The maximum number of axes has been increased to 30 experimentally. The maximum number of axes+extruders has been increased to 32. Axis letters XYZUVWABCD and a..z may be used when using these boards.
- [Duet 3 MB6XD] Added detection of the forthcoming MB6XD 1.01 board
- [Duet 3] Added MQTT publisher support. This is still work in progress. It is currently tested on the Duet 3 Mini WiFi and the WiFi module must be running version 2.1beta3 or later of DuetWiFiServer. It may also work on the Duet 3 MB6HC 1.02 board with the optional WiFi module but this has not been tested. It is not yet implemented on Ethernet interfaces.
- [Duet 3 EXP1HCL] [Duet 3 M23CL] Added experimental velocity feedforward parameter V to the existing M569.1 PID parameters. The default value is zero. Note, the standard step tuning move does not use this parameter, therefore if you use a nonzero value then you need to use a regular G1 move instead when you perform PID tuning.

Internal changes:
- Upgraded FatFs from version 0.14b to 0.15 patch 2
- [Duet 2] [Duet 3 MB6HC] [Duet 3 MB6XD] Freed up 216 bytes of RAM

Object model changes:
- Added Boolean field inputs[].active which is true if the input is is in active mode i.e. executing commands, false if it is assigned to a motion system other than the current one. This will always be true except for the File and File2 inputs.
- Added Boolean field state.thisActive which is shorthand for inputs[state.thisInput].active
- Added float field move.axes[].backlash which is the configured backlash compensation for the corresponding motor in mm
- Added integer field move.backlashFactor which is the configured M425 S parameter
- Added integer field state.gpOut[].freq which is the configured PWM frequency of the port
- Added state.startupError which is either null or contains fields message (string), file (string) and line (integer) corresponding to the first error message that was generated during startup.
- Increased the reported precision of state.gpOut[].pwm from 2 to 3 decimal places

Fixes for bugs new in RRF 3.5beta1:
- Fixed crash or strange behaviour after using G32 for true bed levelling
- "echo move[N].drivers[M]" gave an array out of bound error when M was nonzero but less than the number of drivers for axis N
- "echo move[N].drivers" reported incorrect values
- When a macro completed the system waited for motion to stop. This was a particular problem if daemon.g regularly called a macro.
- The extruder position reported by DWC and in the object model was always zero
- New M291 messages did not overwrite older ones (see changes to M291 listed earlier)
- Fixed memory leak when nested arrays were used
- Axes whose names were lowercase letters could not be created
- [Duet 3] Updating a Duet 3 main board used as an expansion board over CAN didn't work
- [Duet 3] When the main board in a CAN-connected system was reset, any other main board used as an expansion board lost its CAN connection
- [Duet 3] The reported machine coordinates were always taken from motion system 0 even when motion system 1 was active
- [Duet 3] On tool changers, if the tpre or tpost file used M208 to change an axis limit when the tool was outside that axis limit, and the next move referred to rotational axes only but caused no motion (e.g. a tool coupler move when the coupler was already in the required position) then incorrect motion could occur on the move after that.

Fixes to bugs also present in RRF 3.4.5:
- When starting a print, DWC and PanelDue did not always update the displayed information for that file, depending on the file contents
- The reduced accelerations set by M201.1 or their default values were used when executing special moves even if they were higher than the normal M201 values
- When running a job or macro file that used CRLF as the line ending, the line number was incremented twice per line
- When M500 P10 was run the G10 tool offset lines added to config-override.g has spurious 0.0 values at the end
- When two M569.5 commands were sent in quick succession so that the first one was still in progress when the second one was sent, if the rate of data collection was high then the board would sometimes reset with a memory protection fault
- If temperature sensors were added or removed while an extruding move was being started, a reset might occur
- If temperature sensors were added or removed while Z probing and a trigger height temperature coefficient was in use, a reset might occur
- If a FTP client executed a CHUP command that moved to the root directory, a subsequent PWD command returned path "" instead of "/"
- If M574 commands were executed frequency then the Duet would occasionally reset with a "stuck in spin loop" software reset code
- [Duet 3] When a Duet 3 main board was used as an expansion board, with some print files a memory leak would occur which could eventually cause the board to reset with an Out Of Memory error recorded in the M122 software reset data
- [Duet 3 MB6HC - version 1.02 with WiFi module] If M552 was used to put the WiFi module into idle or disabled mode, any existing Ethernet HTTP sessions were disconnected temporarily
- [Duet 3 MB6HC - version 1.02 with WiFi module] If the WiFi module had never been enabled then M112 displayed uninitialised values for the WiFi error counts
- [Duet 3 MB6HC - version 1.02 with WiFi module] If the reset button was used to reset the Duet then the WiFi module was not reset
- [Duet 3] The B parameter passed to filament-error.g when a filament event occurred was always zero
- [Duet 3] M952 didn't accept parameter B0

RepRapFirmware 3.5.0beta1
=========================

Breaking changes since 3.4.5:
- **M667 is no longer supported**. To select CoreXY mode use M669 K1 instead.
- The use of M1 to end a job is deprecated. The M1 command no longer runs file sleep.g, instead it runs stop.g like M0. In future we expect to change the behaviour of M1 to be in line with the NIST standard.
- **It is no longer acceptable to use the G1 S parameter instead of the H parameter to indicate a homing move or other special move**. In previous versions the S parameter was accepted when not in laser mode but a warning message was generated.
- When a print is cancelled, cancel.g is run regardless of whether all axes are flagged as having been homed. You may need to modify your cancel.g file to check whether axes have been homed before trying to move them.
- The error descriptions in heater fault event messages and in the response when M308 is used to query a sensor have been replaced by shorter error codes, e.g. "short-circuit in sensor" has been replaced by "shortCircuit" and "success" has been replaced by "ok". These error descriptions are now the same as in new object model value sensors.analog[].state.
- [Duet 2] Scanner support has been removed. It was only enabled in the Duet 2 build and as far as we know, it was no longer used.
- [Duet 2] Rotary delta kinematics is no longer supported. This change has been made to free up flash memory space for new features.
- [Duet 3 MB6HC] [Duet 3 MB6XD] Lowercase letters ghijkl may no longer be used as axis letters. The complete set of available axis letters is now XYZUVWABCDabcdef.
- [Duet 3 EXP1HCL] **The M569.1 configuration parameters have changed**. For quadrature encoders, the C parameter is now the number of quadrature pulses per revolution. The new S parameter is the number of full steps per revolution, default 200.
- [Duet 3 EXP1HCL] Default warning and error thresholds are now set for generating events when the driver fails to maintain position

Known/suspected issues:
- M303 heater tuning can no longer be cancelled by sending M0
- [Duet 3] Updating a Duet 3 main board used as an expansion board by uploading the file and/or sending M997 to the actual main board does not work in this release
- [Duet 3 EXP1HCL] When collecting data using the Closed Loop Tuning plugin using the "As fast as possible" setting you are more likely to see Data Lost errors in the file than before. We believe this is because the EXP1HCL firmware is now more efficient and "as fast as possible" is faster than before. If you experience this issue, try selecting e.g. 10000 or 5000 samples/sec instead of "as fast as possible".
- [Duet 2 WiFi] [Duet 3 Mini WiFi] [Duet 3 MB6HC - version 1.02 with prototype WiFi module] If using DuetWiFiServer 2.1beta2 the report generated by the new M582.2 command loses some initial characters of the SSID
- [Duet 2 WiFi] [Duet 3 Mini WiFi] [Duet 3 MB6HC - version 1.02 with prototype WiFi module] If using DuetWiFiServer 2.1beta2 then when the wifi module is running in station mode the RSSI is always reported as 0
- [Duet 3] The support for multiple motion systems in this release is EXPERIMENTAL and the specification is likely to be changed to better support user requirements. If you wish to use, please be careful (e.g. reduce motor currents to mitigate any unexpected behaviour) and report your experience to us on the forum.

New features and other changed behaviour since 3.4.5:
- G69 command now waits for all motion to stop before being executed
- G73 (inverse time mode) and G74 (normal feed rate mode) commands are now supported experimentally
- M0 no longer sets drivers to idle current immediately
- M2 (end job) command is now supported. It behaves the same as M0.
- M17 (enable drivers) command now waits for all motion to stop before being executed
- M18 (disable drivers) command now activates (i.e. removes power to) any associated motor brake(s) by 200ms before turning the motor(s) off. We intend to make this time configurable in future.
- M22 now checks whether there are any open files on the SD card and doesn't unmount it if there are
- M81 command now supports the new D (delay) parameter
- M200 command now supports the new S parameter so that volumetric extrusion can now be enabled/disabled without changing the filament diameter, and vice versa
- M291 command now supports new message box modes 4, 5, 6 and 7. These are supported by DWC but not yet by PanelDue.
- M303 command now has an optional Q (Quiet) parameter to suppress the suggestions to edit config.g or run M500 when it finishes. Use this if you run M303 inside a macro that saves the new parameters automatically.
- M570 command supports a new R parameter, which is the maximum number of consecutive bad temperature readings allowed before a heater fault is triggered
- M582 command can now set triggers pending unconditionally using the new S parameter
- When a print file completes normally then file stop.g is run automatically even if the print file did not end with a M0 command
- Array-valued user variables are now supported
- If an array-valued item is used as an argument to the echo command, the array elements are now displayed inside [ ] instead of displaying [array].
- New function fileexists(filename) is now available in conditional GCode
- The Duet3Expansion project supports an experimental build for the RPi Pico. This backed up by builds of the CoreN2G, RRFLibraries, CANlib and FreeRTOS projects for the RP2040 processor.
- The Duet3Expansion project supports a build for the prototype Duet3D closed loop motors (M23CL)
- In menu files for 12864 displays the V (visibility) parameter in any menu item may now be an object model expression enclosed in { } returning a Boolean value, as an alternative to one of the existing numeric codes. The N (item number) parameter in a "value" menu item may now be an object model expression enclosed in { } representing the value to be displayed, as an alternative to one of the existing item codes.
- [Hangprinter kinematics] Various improvements have been made
- [Duet 3 MB6HC] [Duet 3 MB6XD] [Duet 3 Mini] Multiple motion systems are supported. See https://docs.duet3d.com/en/User_manual/RepRapFirmware/Multiple_motion_systems. **Caution: this feature is experimental and may not be fully working in this release.**
- [Duet 3 MB6HC] [Duet 3 MB6XD] [Duet 3 Mini] [EXP3HC] [SAMMYC21] BME280 temperature/pressure/humidity sensors connected via SPI are now supported
- [Duet 3 MB6HC] [Duet 3 MB6XD] [Duet 3 Mini] New subfunction S4 of G29 allows selective probing for a height map
- [Duet 3 MB6HC - version 1.02] Experimental support for add-on WiFi module has been added
- [Duet 3 EXP1HCL] Duet3D prototype magnetic shaft encoders are now supported
- [Duet 3 EXP1HCL] Linear quadrature encoders are now supported. The motor must also have a Duet 3 magnetic shaft encoder.
- [Duet 2 WiFi] [Duet 3 Mini WiFi] [Duet 3 MB6HC - version 1.02 with prototype WiFi module] Added functions M587.1 and M587.2 to scan for and list available WiFi networks (needs WiFi firmware version 2.x).

Object model changes since 3.4.3:
- The machine coordinates returned in the object model are now updated during moves. The maximum update rate is once every 200ms.
- Added integer field: inputs[].motionSystem (only on builds that support multiple motion systems)
- Added integer field: inputs[].selectedPlane
- Added Boolean field: inputs[].inverseTimeMode
- Added floating point field: move.extruders[].filamentDiameter
- Added floating point fields: heat.heaters[].maxHeatingFaultTime and heat.heaters[].maxTempExcursion
- Added integer field: heat.heaters[].maxBadReadings
- Added integer array field: fans[].sensors[]
- Added floating point fields: spindles[].idlePwm, spindles[].minPwm and spindles[].maxPwm
- Added floating point field move.currentMove.extrusionRate (returns the current total extrusion rate in mm/sec)
- Added text field sensors.analog[].state (returns "ok" if the sensor is working, otherwise a short description e.g. "openCircuit"
- Added integer field job.lastWarmUpDuration
- Field fans[].heaters[] is now flagged as obsolete. Use fans[].sensors[] instead.
- Removed obsolete fields: job.firstLayerDuration and job.timesLeft.layer

Internal changes:
- Auto detection of WiFi module type in WiFiFirmwareUploader. This does not include selecting the correct WiFi firmware binary automatically.

Bug fixes since 3.4.3:
- If only one of the X any Y axes had been homed and a normal move along that axis was commanded when nonzero G68 coordinate rotation was in effect, the move should have been rejected because it involved moving the un-homed axes
- A rr_model or M409 object model query with a key of the form "global.myvar" reported on all global variables, not just the requested one
- A rr_model or M409 object model query ignored an attempt to select a member from or index into a value of a primitive type. For example, a request for "state.currentTool[0]" returned the value of state.currentTool instead of null.
- It was already prohibited to assign an object value to a variable using the set command, however the check for creating a variable with an initial object value was missing. If you did create such a global variable (e.g. "global a1=move.axes[1]") then DWC looped trying to connect because RRF returned bad JSON.
- When evaluating expressions, #global.xxx where the value of xxx is a string returned the string instead of the length. #(global.xxx) worked correctly.
- When a job was paused or power was lost and a tool spindle was turning, the resurrect.g file did not include the commands needed to restore the spindle speed and direction
- [Duet 3 Mini] Under certain conditions the USB port could become unresponsive, for example if M575 P0 S0 was used to reinitialise it
- [Duet 3] If several M569.5 closed loop tuning commands were issued in rapid succession, the Duet might reset
- [Duet 3 + SBC] If the SBC connection was reset while the Duet was attempting to send data to it for writing to a file (e.g. closed loop tuning or accelerometer data) then the Duet might reset due to a Hard Fault
- [Duet 3 EXP1HCL] The M569.2 command to read stepper driver registers was not supported

RepRapFirmware 3.4.0 post beta7
===============================
**These are the changes between 3.4.0beta7 and 3.4.0rc1**

Upgrade notes:
- If you are upgrading from 3.4.0beta7 and you are using event handler macro files, note the name changes to the macro files (see below)
- [Duet 3 Mini with BLTouch or servo] **Known issue**: port io1.out does not work properly as a servo port. This will be fixed in the 3.4.0rc2. Ports io2.out and io3.out do work correctly (but note that io3.out is shared with the 12864 display backlight control).
- [Duet 3 Mini, Duet Maestro] The stepper drivers no longer default to stealthchop mode, because of the risk of excessive motor current if the correct tuning move is not executed
- [Duet 3 MB6XD in standalone mode] If you are upgrading a prototype MB6XD board running in standalone mode then you will need to upload file Duet3_SDiap32_MB6XD.bin as well as Duet3Firmware_MB6XD.bin

New features and changed behaviour:
- The macro files run after events are now heater-fault.g, filament-error.g (as in RRF 3.3), driver-error.g, driver-warning.g and driver-stall.g instead of these names with the '-' character replaced by '_'
- Hobby servos can now be used with user-settable refresh frequencies (previously, only 50Hz was supported)
- The tolerance for the actual vs. expected heating rate of bed and chamber heaters has been widened further, to avoid spurious heater faults on bed heaters with poor coupling between the thermistor and the thermal mass of the bed
- The response from M36 now includes details of any PNG- or QOI-encoded thumbnails found near the start of the GCode file
- The M36 command has been extended to provide information about thumbnail images embedded in the GCode file, and a new command M36.1 has been provided to retrieve thumbnail data. Similarly, HTTP command rr_fileinfo has been extended and rr_thumbnail has been added.
- M291 commands are now executed as soon as they are processed. Previously, non-blocking M291 messages were delayed until previous movement commands had been completed.
- M906, M913 and M917 commands with no parameters no longer wait for movement lock
- When the Invert flag is used in the M307 heater model parameters, RRF no longer skips waiting for the requested temperature to be reached if the requested temperature is below 40C. Instead it skips waiting if the requested temperature is above 20C. This change has been made to better support Peltier devices used to cool a print bed below ambient temperature.
- M573 is no longer supported. You can read a heater average PWM from the object model instead.
- [Duet 3 Mini, Duet Maestro] The stepper drivers no longer default to stealthchop mode, because of the risk of excessive motor current if the correct tuning move is not executed
- [Duet 2 WiFi][Duet 3 Mini WiFi] Added support for additional ESP reset codes in preparation for new WiFi module code
- [Duet 3 with expansion/tool boards] When a motor connected to an expansion board is stopped by a probe or an endstop switch, any overshoot caused by CAN latency is now corrected. In particular this means that Z motors can be driven from expansion boards without the accuracy of bed probing being adversely affected.
- [Duet 2] RRF now recognises whether an attached DueX board is version 0.11 or an earlier version. If version 0.11 then it shows that in the M115 response and adjusts the default M308 R parameter for thermistors and PT1000 sensors configured on ports E2TEMP to E6TEMP.
- [Duet 3 MB6HC in standalone mode] It is now possible to use the external SD card on an attached PanelDue, using a special wiring scheme
- [Duet 3 Mini] The maximum number of bed and chamber heaters has been increased to 4 of each (previously was 2 of each)
- [Duet 3 MB6XD prototypes] Support for these prototype boards has been added

Object model changes:
- Field state.deferredPowerDown is added. It is only available after power switching has been enabled by M80 or M81. When provided it normally has value 0 normally and 1 when a deferred power down is pending.
- Field state.thisInput is added. It is not a property of the machine, rather returns the channel number of the input from which the request is received. This allows you to use expression 'inputs[thisInput]' within a macro to retrieve the current parameters (e.g. feed fate) of the GCode source that is executing the macro.
- Fields move.limitAxes and move.noMovesBeforeHoming are added
- Field job.numLayers is added (zero if the total number of layers it not known)
- Array job.thumbnails is added

Bug fixes:
- If you configured a "linear-analog" sensor with the F1 option on a port that does not support filtering then there was no warning and the computation of sensor reading was incorrect
- When generating steps for an extruder the first 2, 4 or 8 microsteps were sometimes generated too rapidly, depending on the fraction of a microstep that was overdue from the previous move
- If a heater was used and then turned off, and the heater temperature then fell to below 25C, then the heater might fail to turn on again, resulting in a heater fault
- If a macro file used a non-blocking M291 command and later used a blocking M291 command then the blocking message popup might be displayed first and then be overwritten by the non-blocking message popup
- M574 with S3 parameter did not work correctly. All motors stopped as soon as one of them stalled (as for S2) instead of each motor continuing to move until stalled.
- If the print was paused during a segmented move (including any G2 or G3 move) then when the print was resumed there was often a delay of many seconds before movement resumed
- The maximum number of filament lengths parsed from a GCode file when reporting file information was limited to the number of extruders, which didn't allow for having more mixing tools than extruders
- [Duet 3 with expansion/tool boards] The M280 command did not work with ports on expansion boards (new bug in 3.4.0beta7)
- [Duet 3] If the M150 command was used to control RGBW Neopixels connected to the dedicated output, and the F1 option was used to set different LEDs to different colours, then the colours were incorrect
- [Duet 2 and DueX] If you used M591 to try to configure a laser or magnetic or pulse-generating sensor on a DueX endstop input or GPIO port then it should have failed with an "unsuitable pin" error, but this check was broken in firmware 3.3
- [Duet 3 MB6HC] and [Duet 3 Mini Ethernet] File uploads over Ethernet sometimes failed with CRC errors
- [TOOL1LC] Temperature readings were inaccurate on some boards using 3.4.0beta7
- [Duet + 12864 display] Adjusting the bed temperature using the live adjust facility did not turn the bed heater on
- [Duet 3 used as expansion board] Added support for M915 and fixed various issues

RepRapFirmware 3.4.0beta7
=========================

Upgrade notes:
- The handling of filament errors have changed. When a filament error occurs, an event is created. To handle the event, RRF runs macro file filament_error.g without appending the extruder number to the file name and without pausing the print first. The extruder number is passed as param.D along with some other parameters. If filament_error.g is not found then the print is paused (running pause.g) and the error is reported.
- The handling of driver stalls has changed. In the M915 command there is no longer a distinction between R2 and R3; both cause an event to be created when the driver stalls. To handle the event, RRF calls driver_stall.g passing the stalled local driver number in param.D and the CAN address of the board concerned in param.B. File rehome.g is no longer used. If file driver_stall.g is not found then the print is paused without running pause.g and the error is reported.
- The handling of heater faults has changed. When a heater fault occurs, an event is created. To handle the event, RRF runs macro file heater_fault.g without pausing the print first. The heater number is passed as param.D along with some other parameters. If file heater_fault.g is not found then the print is paused and the user is notified. **Currently, RRF does not attempt to turn off power to the whole machine if the user does not respond to the heater fault.** We plan to reinstate this or a similar function in release 3.4.0RC1.
- [Duet 3 with expansion/tool boards] Both the main board and expansion board firmware must updated to version 3.4.0beta7, otherwise some functions may not work e.g. accelerometer data collection from tool boards.
- [EXP1HCL] The Duet3Firmware-EXP1HCL.bin file is for the version 1.0 production boards, which are not widely available yet. File Duet3Firmware-EXP1HCLv0_3.bin is for the version 0.3 prototypes. If you have a version 0.3 prototype board then before updating the firmware on that board you must delete or rename Duet3Firmware-EXP1HCL.bin, and rename Duet3Firmware-EXP1HCLv0_3.bin to Duet3Firmware-EXP1HCL.bin.

New features and behaviour changes:
- The heater model now includes non-Newtonian cooling to better predict the variation of cooling rate with temperature and the maximum temperature that would be reached at continuous full power
- The algorithm used to detect a heater fault while heating up now averages the heating rate over a longer period of time, so that noise in the reading is less likely to trigger a spurious heater fault
- Increased maximum extruders to 8 on Duet 3 Mini
- The generated resurrect.g file no longer includes a T-1 P0 command. This is to aid print recovery on tool changers.
- Collecting more than 65535 accelerometer samples in a single run is now permitted
- When an accelerometer run is started, a check is made that the interrupt signal from the accelerometer is not stuck high
- When using TMC2208/2209 drivers, the value of the chopper control register is now checked at frequent intervals against the value that should have been programmed
- When collecting data from EXP1HCL closed loop driver boards, some fields in the .csv file have been renamed to match changes to the plugin
- Build time comments in GCode files generates by REALvision slicer are now parsed
- Handling of filament errors has changed - see the upgrade notes
- Handling of driver stalls during printing has changed - see the upgrade notes
- Heater faults during printing now cause macro heater_fault.g in the system folder to be run it if exist, with the heater number passed in param.D. If it isn't found then the user is notified and the print is paused.
- Heater faults that occur on expansion boards are now reported to the main board and treated in the same way as local heater faults.
- Driver stalls, errors and warnings that occur on expansion boards are now reported to the main board and treated in the same way as local driver errors and warnings. System macro driver_stall.g, driver_error.g or driver_warning.g (as appropriate) is run, if it exists. The local driver number is passed as param.D, the CAN board address as param.B, the encoded driver status as param.P and the error or warning message as param.S.
- When a M291 S2 or S3 command is executed in a macro initiated from PanelDue, RRF now notifies PanelDue if the message is cleared from another source, for example from DWC. PanelDueFirmware will need to be updated to clear the message box when it receives this notification.

Object model changes:
- Fields gain, timeConstant and timeConstantFanOn of heaters[].model are removed. Fields coolingRate, coolingExp and fanCoolingRate are added. 
- Field boards[].maxMotors is no longer flagged 'verbose'
- A new flag 'important' has been added to some object model fields, notably state.messageBox and the fields it contains. The "i" flag in the object model request flag indicates that these fields should be returned even if they would not normally be returned (for example because the "v" flag is also used) and that these fields should be return even when they have null values. The main purpose of this is to notify PanelDue of these fields when the Aux GCode channel is unable to make object model requests because it is executing a macro.

Bug fixes:
- In some circumstances the machine state was still be reported as "Changing tool" after a tool change had completed. This was a new bug in 3.4.0beta6.
- Unpredictable behaviour might occur when using a large number of mesh probe points (more than 416 points for most Duets)
- Extrusion would stop when processing a move so tiny that it would take less than 0.7 microseconds to execute
- When evaluating an expression of the form "A & B", if A was false but a subexpression within B contained an array indexing operation in which the index had an undefined value, error message "expected integer expression" was produced and execution terminated. Similarly for expressions of the form "A | B" when A was true.
- When M572 was used to change pressure advance, DWC and DSF were not informed that this part of the object model had changed, so the object model displayed in the DWC object model browser showed the old value.
- If GCode file generated by Superslicer had an estimated build time of a day or more, RRF parsed the build time comment incorrectly
- Object model field move.kinematics.inverseMatrix contained values from the forward matrix instead of the inverse matrix
- [Polar Kinematics]The code to limit speed and acceleration for polar kinematics didn't always work correctly
- If M591 S# S1 was used to enable a filament monitor after printing has already started, the filament monitor data was reset. This could lead to a spurious "no data received" filament error.
- [Duet] With PanelDue, if a macro file was initiated from PanelDue, and that file used a M291 S3 command followed later by a M291 S2 command followed later by another command that took some time to execute (e.g. another M291 S3 command) then the M291 S2 message was not displayed
- [Delta Kinematics] Under some conditions, incorrect tower movement occurred (new bug in RRF 3.4beta series)
- [Polar Kinematics] Fixes to polar kinematics
- [Duet 3 expansion/tool boards] If a Linear Analog sensor was configured on an expansion or tool board, the board crashed
- [Duet 3] If M122 was run when the printer was halted, the machine reset and recorded a Hard Fault
- [Duet 2 SBC] The aux port is now configured for a PanelDue at 57600 baud by default so that automatic test equipment can test the board when there is no SBC connected
- [Duet 2 SBC] Height maps were not saved to file in 3.4.0beta6
- [Duet 3 Mini][TOOL1LC] On a small number of systems it has been observed that a TMC2209 driver would occasionally increase motor current unexpectedly. We don't believe this was a software issue. However, the software now checks the chopper control register frequently; and if it is found to be wrong then the firmware corrects is and records a "cc" error. The count of these errors can be seen in the M122 diagnostics report for the driver.
- [Duet + SBC] SBC file requests were not fully invalidated
- [Duet 3 MB6HC + Hangprinter Kinematics with ODrives] Fixes to the ODriver CAN interface
- [Duet 3] Duet 3 Main boards used as expansion boards did not announce themselves to the master main board, so they did not appears in the 'boards' part of the object model

RepRapFirmware 3.4.0beta6
=========================

Upgrade notes:
- **Important**! After changing tool, RRF no longer moves the new tool head to the coordinates at which the old tool head was at when the Tn command was actioned. In most situations this should not matter, because GCode generators usually generate commands to move to the correct XYZ position after generating a Tn command. Usually, they restore XY before Z. However, Cura does it the other way round, which risks dragging the tool head across the print. Therefore when using Cura, or in any other situations in which you want to restore the old behaviour, we suggest you add command G1 R2 X0 Y0 Z2 Fxxx followed by G1 R2 Z0 Fxxx to the end of your tpost#.g files, if you don't already use those or similar commands.
- There is no longer a power supply control pin assigned by default (in previous firmware versions, PS_ON was assigned by default). Therefore, M80 and M81 will not work until you have assigned a power control pin. If you want to control the power supply, you should use assign a pin using either M80 or M81 with the C parameter in config.g. Use M80 if you want to start with power on, or M81 if you provide separate 5V power and you want to start with VIN power off.

Known issues:
- After a tool change, the status in DWC and the object model field state.status may continue to be reported as "Changing tool"

New features and changed behaviour:
- After a tool change, the new tool is no longer moved to the position that the old tool was at when the tool change started (see the Upgrade Notes section).
- Input shaping types "mzv" and "zvddd" are now supported, in addition to the other types that were supported already
- G68 and G69 are implemented on an experimental basis when the selected plane is the XY plane. Use this with caution until more testing has been done.
- If an attached magnetic filament monitor running version 4 firmware is unable to start because of a magnet problem, RRF now shows the error in the M591 response and M122 report
- When stall detection endstops are used, the acceleration of any move for which a stall detection endstop is enabled is reduced
- The reduced accelerations used by Z probing and stall homing moves can now be configured using command M201.1
- M591 now reports whether all extruder movements or just printing moves are checked when using a Duet3D magnetic or laser filament monitor
- The maximum depth for nesting macro calls and M120/M121 has been increased from 7 to 10
- M81 now accepts a C parameter, allowing a PS_ON pin to be assigned in config.g while leaving VIN power turned off
- The PS_ON pin is no longer allocated as a power control pin by default. See the upgrade notes.
- [Duet 3] Heaters, fans and filament monitors are now supported on these boards when they are switched into expansion mode using M954. Caution: this has not been tested thoroughly!
- [Duet 3 with expansion/tool boards] Expansion boards now track the temperatures of all sensors in the system. This means that a thermostatic fan connected to an expansion board can now be controlled by sensor(s) on different expansion boards(s).

Object model changes:
- Field fans[].frequency is added (the PWM frequency). This was already shown by DWC, however as RRF did not report the value DWC always displayed the default value of 250Hz.
- Fields move.shaping.amplitudes[] and move.shaping.durations[] are added
- Fields move.rotation.angle and move.rotation.centre are added
- Field move.kinematics.segmentation is added. It is null if the current kinematics is not using segmentation, else it has values segmentsPerSec and minSegmentlength.
- For magnetic and laser filament monitors, field filamentMonitors[].configured.allMoves is added

Bug fixes:
- Fixed typo in message "the height map was loaded when the current Z=0 datum was not determined **by** probing"
- Fixed issue with configuring a temperature sensor of type "thermocouple-max31856" on an expansion board (again).
- The number of decimal places to which an expression was displayed in an echo command was sometimes lower than desirable if a division operation was involved in computing the value
- M0 when not paused always turned the heaters off even if there was a stop.g file
- G1 H2 moves involving only rotational axes did not always work
- Short extruder movements caused magnetic, laser and pulsed filament monitors to report under-extrusion
- Possible race conditions in the magnetic, laser and pulsed filament monitor code have been fixed. This may reduce the occurrent of spurious paused due to reported under or over extrusion.
- DWC did not report the calibration figures magnetic, laser and pulsed filament monitors
- The extruder position reported in the object model and by DWC was always zero
- In laser mode, the laser could be left turned on for up to 5ms after the end of a move
- Z probe types 1,2,3 and 5 are only supported for Z probe 0 but no error message was generated if you tried to use one of these types for a Z probe other than probe 0
- M669 for kinematics that are not usually segmented did not report the segmentation values if segmentation was enabled
- M669 did not report the current A and F parameters when using Polar kinematics
- Requests for ocsp-over-http were not recognised if the requested filename started with "ocsp" instead of "/ocsp"
- The default M203 maximum speeds, M201 accelerations, M566 jerk rates and M558 speeds were not set correctly (this was a new bug in 3.4beta)
- [Polar Kinematics]When using Polar kinematics the A and F parameters didn't work (this was a new bug in 3.4beta)
- [Polar Kinematics]When using Polar kinematics, XY movement was not permitted until Z had been homed
- [Duet + SBC] Object model variables that represented a date and time, a processor unique ID or a port name could not be passed to DSF. One consequence of this is that they could not be used in echo commands, except as part of a larger expression.
- [Duet 3 MB6HC] Fixed stall detection sensitivity change
- [Duet 3 MB6HC] With DotStar LED strip. If the brightness M150 P parameter (brightness) was not a multiple of 8 then the blue LED level was incorrect
- [Duet Maestro] The Zprobe MOD pin went low after approx. 45ms after startup. This confused an attached BLTouch which was starting up, causing it to go into error mode. This delay has been reduced to about 20ms.

RepRapFirmware 3.4.0beta5
=========================

Known issues:
- [Duet 3 MB6HC] The stall detection sensitivity has changed and it is harder to find settings that work. If you use stall homing with the MB6HC then you may wish to wait for the next beta. 

Upgrade notes:
- If you upgrade tool or expansion board firmware without also upgrading the main board firmware, then the tool or expansion board will not appear in the object model in the "boards" array
- [Duet 3 in standalone mode] The default MAC address will change in this release. This means that your router is likely to assign it a different IP address from the previous one. If you have a DHCP address reservation for the Duet configured in your router, you will need to update it for the new MAC address.
- [EXP1HCL] You will need to re-tune your PID parameters. High P and D values are more likely to cause oscillation than before. 

New features and changed behaviour:
- [Hangprinter Kinematics]Hangprinter support has been improved, in particular Hangprinter 4 is supported by the Duet 3 MB6HC board + EXP1XD boards, using the secondary CAN bus to configure the ODrives (thanks Torbjørn Ludvigsen)
- M280 commands to reset babystepping to absolute values (e.g. M290 R0 Z0.0) are once again permitted even when the axes concerned are flagged as not having been homed; however if the axes have not been homed then no movement will be performed
- When updating PanelDue firmware, the firmware file is checked to make sure that it is not too large
- The unique IDs of CAN-connected expansion boards are now included in the object model, in their boards[] entries
- [Duet 3 with expansion/tool boards] M122 for expansion boards now returns min, current and max values for VIN and (if supported) V12. As for the main board, each use of M122 resets the min and max values.
- [EXP1HCL] The M569.5 command may now use higher sample rates. If using a high sample rate results in the sample buffer overflowing then sampling will be stopped at that point, data already collected will be written to the file, followed by "Buffer overflowed" on a new line.
- [EXP1HCL] When the M569.5 commands includes a V parameter, the motor will be enabled automatically, as for the M569.6 command
- [EXP1HCL] When executing a tuning move there is now a 100ms delay before starting the move, to allow the motor brake to be released and the driver to be enabled
- [EXP1HCL] The number of tuning moves has been reduced to simplify tuning. V1 does basic tuning (polarity detection, zeroing for relative encoders, and CPR checking) and is needed after every power on regardless of the encoder type. It moves up to 4 full steps in either direction and returns to the original position. V2 performs calibration of magnetic motor angle sensors. It performs up to two complete motor resolutions. If successful then the calibration data is stored in non-volatile memory so that it need not be run again. No other tuning moves are supported at this time.
- [EXP1HCL] In closed loop mode the minimum holding current in percent is now set by the M569.1 H parameter. In open loop mode, M917 is used as before.

Object model changes:
- All boards[] objects now include the unique ID of the corresponding board if known. Previously, only the entry for the main board included the unique ID.
- Expansion boards now have separate firmwareVersion and firmwareDate properties in the boards[] object. Previously, firmwareVersion held both the version and the build date. Both the main boards and the expansion boards need to run firmware 3.4.0beta5 for this to work correctly.

Internal changes:
- FatFs has been upgraded from version 0.13c to 0.14b

Bug fixes:
- [Duet + SBC] Expressions such as "abs(move.calibration.initial.deviation - move.calibration.final.deviation) < 0.000" resulted in a "Expression nesting too deep" error
- [Duet 2] If a TMC2660 driver was removed from the Duet or Duex then none of the TMC2660 drivers would start up
- [Duet 3 with expansion/tool boards] In the object model the minimum values of VIN and V12 for expansion boards were always zero even if the board had been reset after power up
- [Duet 3 in standalone mode] When generating default MAC address, the last byte of the processor unique ID was not used. This could lead to MAC address clashes when two boards from the same manufacturing batch were used on the same network.
- [EXP1HCL] When collecting data from the closed loop motion controller, the last variable that was requested to be collected was not collected properly
- [EXP1HCL] Tuning moves were executed too fast for some types of stepper motor
- [EXP3HC] The buffer used to store the sensor type name in a M308 command was too short to accommodate "thermocouple-max31855"

RepRapFirmware 3.4.0beta4
=========================

Known issues:
- [Duet + SBC] If a print is paused then in many cases the print will restart from the start of the file instead of from the paused position

New features and changed behaviour:
- When upgrading the main board firmware, if the IAP file is not found in /firmware then RRF looks for it in /sys
- M80 now has an optional C parameter allowing the PS_ON port and polarity to be changed
- M98 with R parameter but no P parameter is supported, to control whether pausing is permitted while macros are executed
- M955 when the accelerometer is connected to an expansion board now behaves the same as for accelerometers connected to the main board, i.e. it no longer reports the configuration when a configuration command completes successfully
- In conditional GCode, the unary + operator can now be used to convert a value of type DateTime to a number of seconds from the datum.
- In conditional GCode, function datetime(X) is added, to convert X (an integer, or a string with format yyyy-mm-ddThh:mm:ss) to type DateTime
- M404 no longer supports the D (nozzle diameter) parameter
- M309 (set/report heater feedforward) is supported
- M569.2 is now implemented on CAN-connected expansion boards
- All main board firmware files now include a version string which can be found via the vector table. Previoualy this was implemented in expansion board and bootloader firmware only.
- When switching out of laser mode using M451 or M453 the port assigned to control the laser is released automatically
- M290 (babystepping) is no longer permitted on an axis that has not been homed
- M122 B# and M115 B# where # is the CAN address of a tool board now include the tool board hardware version to the extent that it is known

Object model changes:
- state.atxPower is no longer flagged 'live'. It is present if at least one M80 or M81 command has been executed and the PS_ON port is valid.
- state.atxPowerPort is added, present under the same conditions as atxPower
- state.macroRestarted is added. Its value is normally false, but when resuming a print that was paused while the file input stream was executing a macro, it is true at the start of the macro, until a regular G, M or T command (but not meta command) is executed. Therefore it can be tested at the start of a macro, to determine whether the macro was restarted after a pause or a power failure.
- tools[].feedForward is added, giving the feedforward coefficient for each heater
- [ATE mode only] Magnetic filament monitors now provide additional fields: agc mag position
- [ATE mode only] Laser filament monitors now provide additional fields: brightness position shutter

Internal changes:
- When bed probing using G29, method IsReachable now sets the Z coordinate of the coordinates parameter to the probe starting height. Any other axes are set to the current coordinates. This is to aid kinematics classes for which IsReachable needs to know the Z coordinate, e.g. Hangprinter.  Previously, the values of coordinates not included in the axes bitmap parameter was undefined.
- [Duet + SBCe] Filament handling is now done by RRF, not by the SBC

Bug fixes:
- [Delta Kinematics]The step calculation for delta printers occasionally resulted in one microstep being taken in the wrong direction, resulting in leaning prints
- Motor idle timeout did not work
- M42 Jn C"nil" didn't release the port if it was on an expansion board (the fix is in the expansion board firmware)
- M106 without parameters reported the requested speed (last S parameter) when the fan was thermostatic, even though the S parameter is ignored for thermostatic fans
- M500 now automatically saves the G31 parameters if they were previously loaded from config-override.g or saved using M500 P31
- M906, M913 and M913 updated the object model but did not increment the corresponding sequence number. This meant that the corresponding values in DWC and DSF were sometimes out of date.
- Bed levelling (leadscrew adjustment) moves were delayed until a normal move command was executed
- String parameters to macros were sometimes rendered invalid
- When a line of received GCode included a line number and checksum, RRF ignored a bad checksum
- When a GCode input channel was set up to require checksums (e.g. as is normal for a PanelDue port), if the checksum was missing then the line was executed in any case
- Heater fault detection was too sensitive during the heating up phase
- When running tuning on a prototype EXP1HCL closed loop board, the processor was stuck while waiting for a response, and if tuning took more than 20 seconds then the main board would reset with a "Stuck in spin loop" error

RepRapFirmware 3.4.0beta3
=========================

New features and changed behaviour:
- Input shaping is supported experimentally on the Duet Maestro
- The ACT LED on the Duet3 Mini is supported
- The option to append a re-only file system to the firmware binary an the end of the build process has been added
- The H parameter of M0 is no longer supported. This means that if a print finishes with M0 and there is no stop.g file, all heaters will be turned off. Likewise, if a print is cancelled and there is no cancel.g file, all heaters will be turned off. Use a stop.g and/or cancel.g file if you want to leave heaters on.
- M567 may now be used without a P parameter, in which case it defaults to the current tool
- M569.7 (configure driver brake port) is supported, initially on the main board only
- M955 with parameters other than P no longer returns the accelerometer details if the command was successful. M955 with just the P parameter still does.
- echo >"filename" ... and echo >>"filename" ... are now supported
- When a fan is configured as thermostatic using M106, the S parameter is now ignored. If a single T value is given, then when the temperature is above the T parameter the fan will run at the PWM specified by the X (maximum PWM) parameter (default 1.0).
- The EXP1HCL closed loop driver board is now supported
- The maximum number of fans supported on Duet 3 systems is now 20

Object model changes:
- Added field canReverse to Spindle
- Added fields percentCurrent and percentStstCurrent to move.axes[] and move.extruders[]
- Heater PWM is now reported to 3 decimal places (was 2)
- boards[].vin, boards[].v12 and boards[].mcuTemp for CAN-connected expansion boards are now populated if known and null if unknown
- boards[].accelerometer is now added. It is null if there is no accelerometer connected to that board; otherwise it has fields "runs" and "points". "runs" is the number of runs commanded that completed or failed. "points" is the number of data points written to file when the last run completed, or usually 0 if the run failed.

Bug fixes:
- M106 proportional thermostatic control (i.e. using two T values) didn't work
- M150 would hang if the LED type required bit-banging and the movement queue was not empty when it was executed
- M505 did not report an error if the specified folder did not exist
- M568 did not allow the P parameter to be omitted
- The M584 command did not accept an array expression as a parameter value
- M600 did not work in SBC mode
- If a M956 command selected only some axes to collect accelerometer data for, and the orientation was not 20, then some collected axis data might be all zeros or from the wrong axis
- Pressure advance was reported incorrectly in the object model
- Detection of initial heating failure did not happen for heaters with slow heating rates
- Under some conditions (most likely with a short movement queue length and many short moves) the movement queue would stall and the machine came to a standstill. When this happened, it could be restarted by pausing and resuming the print.
- Local variables created within a job file were not cleared when the job completed or was cancelled
- [Duet 3 expansion/tool boards] If a PT1000 sensor was configured but not connected, RRF reported a crazy temperature
- [Duet 3 tool boards] A small number of tool boards gave obviously inaccurate temperature readings when running tool board firmware 3.4.0beta2

RepRapFirmware 3.4.0beta2
=========================

Upgrade notes:
- Where a GCode parameter accepts multiple values, you can no longer use a mixture of literals and expressions (which was previously supported in standalone mode only). However, the whole parameter can now be an array expression. For example, M92 E{var.e1}:400:{var.e3} will no longer work and must be replaced by M92 E{var.e1,400,var.e3}.
- The H parameter of the M0 and M1 commands has been removed. Heaters will always be turned off when these commands are executed; except that if M1 is used to cancel a print that is paused and file cancel.g exists, cancel.g will be run and heaters will remain on unless cancel.g turned them off. Previously, M0 H1 or M1 H1 would leave heaters turned on.

New features and behaviour changes:
- Input shaping types ZVD, ZVDD, EI2 and EI3 are supported, except in the Duet Maestro build. See the M593 command in the Duet3D GCodes wiki page. DAA is no longer supported except in the Duet Maestro build.
- A floating point expression can now be used where a driver ID is expected, provided that the value of the expression is close to a whole number plus a whole number of tenths
- Array expressions are now supported in GCode parameters that expect multiple values, both in standalone and SBC modes using syntax { expression, expression, ... }. For example: M92 E{var.e1,var.e2}
- Files with extension .nc are now assumed to be GCode files and parsed for all the usual parameters
- Improved the speed of display refresh on 12864 displays with ST7567 controllers
- LIS3DSH accelerometers are now supported in addition to LIS3DH (for accelerometers connected to SAMMYC21 boards, needs new SAMMYC21 firmware too)
- The M956 command now accepts an optional F (filename) parameter
- G10 L2 and G10 L20 commands now accept the P0 parameter, meaning use the current coordinate system (LinuxCNC extension)
- Values of type DateTime can now be compared using equality and comparison operators
- The F parameter of the M563 command can now be F-1 meaning there are no print cooling fans for this tool
- New state "Cancelling" (meaning that the print has been cancelled and cancel.g is executing) is reported in the object model and displayed by DWC
- [Duet + SBC] Resume after power fail and resume after pause/power down are now supported
- [Duet 3 with expansion/tool boards] Improved the reporting of clock jitter on CAN-connected expansion boards
- [Duet 3 with expansion/tool boards] Implemented M569.2 for CAN-connected drives (needs new expansion/tool board firmware too)

Object model changes:
- The value of job.build.currentObject may now be greater than the length of the job.build.objects array. This is because the size of job.build.objects is limited to conserve memory (to 20 on Duet 2 or 40 on Duet 3), whereas when M486 labelling is used up to 64 objects can be numbered and individually cancelled.
- Added field tools[N].isRetracted
- The Z offset of a Z probe is now reported as the negative of the trigger height instead of always being zero

Bug fixes:
- If the slicer uses the M486 command to label objects in the GCode file, and there were more than 20 (Duet 2) or 40 (Duet 3) objects, then RRF crashed when printing the file
- If you homed any axes or changed tools when workplace coordinates are in use, then any absolute moves in the homing or tool change files had workplace coordinate offsets applied; whereas they should not
- When M955 reported the configuration of an accelerometer that is connected to the main board using SPI, the orientation was always reported as 20 even if a different orientation had been selected by means of the M955 I parameter
- The subtraction operator between two values of type DateTime errored out
- When using the & operator in conditional GCode, if the first operand was false then an error might be reported and the macro aborted when parsing the second operand. Similarly if the first operand of | was true.
- [Duet 3 with expansion/tool boards] If a "stuck in spin loop" error occurred then RRF tried to turn off all heaters. This led to an assertion error if any of the configured heaters was connected to an expansion or tool board, so the details of the original error were not recorded in the software reset data.
- [Duet 3 with expansion/tool boards] M569 and M569.1 did not wait for movement to stop when the P parameter was a remote driver
- [Input shaping branch only] Several bugs related to input shaping have been fixed

RepRapFirmware 3.4.0beta1
=========================

Known issues:
- If the slicer uses the M486 command to label objects in the GCode file, and there are more than 20 (Duet 2) or 40 (Duet 3) objects, then RRF crashes when printing the file. This bug is also present in release 3.2.x and 3.3. 
- If you home any axes when workplace coordinates are in use, then any absolute moves in the homing files have workplace coordinate offsets applied; whereas they should not. This bug is also present in release 3.3.
- When M955 reports the configuration of an accelerometer that is connected to the main board using SPI, the orientation is always reported as 20 even if a different orientation has been selected (and is being used) by means of the M955 I parameter. This bug is also present in release 3.3.
- Sending a M956 command that refers to an accelerometer on a CAN-connected board via the Pi (e.g.rom DWC) does not work and report that the accelerometer was not found. Workaround: send the command to the Duet from a PanelDue or via USB instead. [This will need to be fixed in DSF]

Upgrade notes and behaviour changes:
- [Duet + SBC] This version of RepRapFirmware requires Duet Software Framework version 3.4.0beta1
- M106 with both P and R parameters is no longer supported. M106 with R parameter but no P parameter works as in release 3.3.
- DHT11 temperature/humidity sensors are no longer supported. DHT21 and DHT22 sensors continue to be supported.
- Previously, if a G- or M-code did not have any variants with fractional parts, any fractional parts would be ignored. For example, M114.1 would be treated the same as M114. Now, M114.1 will provoke a "not implemented" warning; but M114.0 will still be treated the same as M114.

New features and changed behaviour:
- Collection of accelerometer data is now supported in SBC mode
- DHT11 temperature/humidity sensors are no longer supported
- DHT21 and DHT22 sensors now use less RAM
- The first layer height of the file being printed is no longer reported in the object model or by M408
- The number of layers of the file being printed is no longer reported in the object model
- G- and M-codes with fractional parts in the code number can now be implemented using macro files. For example, if RRF received command M1134.1 then it will look for file M1134.g. This works even if the main code without fractional parts is already implemented by RRF; for example, you could provide file M114.1.g to implement code M114.1.
- When creating a heater using M950 with H parameter, multiple output ports can now be used
- M955 with just a P parameter now reports the SPI frequency if the accelerometer is connected via SPI
- Added M956 F"filename" parameter
- [Duet 2] Increased maximum number of RGB NeoPixel LEDs on Duet 2 WiFi/Ethernet from 60 to 80
- If a G31 command specifies H and/or T parameters but they are not valid, the G31 command is no longer aborted and the remaining parameters are processed
- [Duet 3 MB6HC] The second CAN port is now configured and enabled. It uses plain CAN 2.0 protocol (not CAN-FD) and a default bit rate of 250kbps. It is provided primarily to facilitate configuration of external devices (e.g. ODrive) in forks or future versions of RRF.

Object model changes:
- Field heaters[].avgPwm is added
- Field heaters[].model is no longer flagged 'verbose'
- Fields job.file.firstLayerHeight and job.file.numLayers are removed

Bug fixes:
- M117 commands processed when the movement queue was not empty gave rise to "string too long" error messages
- If the selected kinematics had both rotary and linear axes, and commanding movement of a rotary axes only required movement of a motor controlling a linear axis, then the feed rate calculation failed
- [Duet 3 with expansion/tool boards] If some axes were driven using external drivers only, the main board could send moves too fast to the expansion board(s), which could eventually result in lost moves

RepRapFirmware 3.3beta3
=======================

Upgrade notes:
- M675 can now only be used with a probe, not with an endstop (which didn't make much sense anyway). The K or P parameter must be provided.
- M675 now uses parameter K for the probe number, in keeping with G29 and G30. Parameter P is still accepted as an alternative, for backwards compatibility.
- M675 now calls the deploy and retract files for the selected probe
- In the unlikely event that you have multiple Z probes and they all need the same non-empty deploy/retract sequence, you will need to create separate deployprobeN.g and retractprobeN.g for each probe, where N is the probe number. This is because only probe 0 now falls back to looking for deployprobe.g and retractprobe.g.
- Previously, when M675 was executed the final position was saved in restore point 2, however this behaviour was not documented. The final position is no longer saved in a restore point. Use can use the G60 command after M675 if you want to save the position.
- M585 now requires the F parameter to be provided
- M585 now uses parameter K for the probe number, in keeping with G29 and G30. Parameter P is still accepted as an alternative, for backwards compatibility.
- Previously, when M585 was executed the initial position was saved in restore point 2, however this behaviour was not documented. The initial position is no longer saved in a restore point.
- Previously, when daemon.g was not found or after it had finished running, RRF paused for 1 second before trying to open it again. That time has been increased to 10 seconds to reduce the load on the SD card. If you need a daemon to execute more often than once every 10 seconds, use a loop inside the daemon.g file.
- [Duet 3 Mini] Immediately after upgrading to this release you may get overheat warning messages for all the stepper drivers. If this happens, turn off VIN power to the Duet, wait a few seconds, and power on again.

New features:
- The M122 report now includes the firmware date and time
- The M122 report now shows the CPU utilisation per task. The reported figures will be inaccurate if more than approx. 90 minutes has elapsed since M122 was last run (or power on if M122 has not been run before).
- Global variables are now included in the object model reported by rr_model and by M409
- New 'exists' function can be used to check whether a variable or parameter exists before using it
- Accelerometers are supported, currently in standalone mode only (not in SBC mode). They can be connected directly to a main board via SPI, or connected to a SAMMYC21 via I2C.
- RGBW NeoPixels LED strips are supported on Duet 3 and Duet 3 Mini
- [Duet 2] Bit-banged NeoPixel LED strips are supported on Duet 2 WiFi/Ethernet. On these boards RRF will wait stop movement while updating the LED strip, so M150 commands should not be issued while the machine is printing, other than at places where a short pause is acceptable such as at layer change and in the start and end scripts.
- The maximum length of a NeoPixel strip is now 240 on Duet 3, 80 on Duet 3 Mini, and 60 on Duet 2
- Tool offsets are now reported to 3 decimal places instead of 2 in G10 and in the object model
- Object labelling in GCode files produced by Ideamaker are now recognised
- Print time remaining comments in GCode files produced by Ideamaker are now recognised and processed like M73 commands
- M25, M226 and M601 all accept a P0 parameter, which causes pause.g not to be run. M24 accepts a P0 parameter, which causes resume.g not to be run.
- Added M569.2 which allows any TMC22xx or TMC51xx stepper driver register to be read or written
- The delay before trying to open the daemon.g file has been increased from 1 to 10 seconds, except for the first time.
- [Duet 3 Mini] As an experiment, the MCU temperature sensor has been enabled. The manufacturer's errata document states that the sensor is not supported and should not be used; however it does appear to give useful readings, on some samples at least.
- [Duet 3 with expansion/tool boards] Endstops and Z probes connected to the main board can now stop motors connected to expansion boards, removing the previous limitation. However, a small amount of undetected overshoot may occur when a homing or probing move is stopped. Until this is resolved in a future release, we advise against repeated probing (e.g for mesh bed compensation) or measuring axis length using G1 H3 moves when the motors concerned are connected to expansion boards.

Internal changes:
- A separate task is now used to finalise moves for execution
- Data returned by TMC2209 drivers is now CRC checked

Bug fixes:
- M150 X parameter was broken in 3.3beta2
- M954 command was broken in 3.3beta2
- When using attached SBC, in 3.3beta2 if an expression returned a string then under some conditions the string would not be returned and error message "unsupported type code 13" would be generated
- M675 command did not work reliably (old bug)
- M675 ignored any deploy and retract macro files for the probe (old bug)
- M675 R parameter did not take account of the inches/mm setting (old bug)
- M675 did not report errors if the probe was already triggered at the start of the probing move, or if the probe was not triggered by the end of the probing move (old bug)
- M585 using a probe ignored any deploy and retract macro files for the probe (old bug)
- M585 using a probe did not report errors if the probe was already triggered at the start of the probing move, or if the probe was not triggered by the end of the probing move (old bug)
- Object model value 'seqs.inputs' was not incremented when various fields of object model array 'inputs' were changed, so DCS and DWC didn't keep the values up to date
- Tool names were incorrectly converted to lowercase and had spaces removed 
- Retrieving 'tools[n].offsets[n]' from the object model failed with an error message
- The 2-driver expansion board on a Duet Maestro or Duet 3 Mini used a separate channel to make it available as a pseudo temperature sensor, however that channel was not accessible. Those drivers are now included in the main channel.
- The object directory state was not saved in resurrect.g because it was incorrectly written to config-override.g instead
- G92 with an axis letter parameter also changed the accumulated extruder position reported by M114
- DAA was often not applied where it should have been
- When M117 was used when moves were queued, the message could be truncated and an "Invalid command" error message could be reported (new bug in 3.3beta)
- When more than about 15 tools were configured, the object model fragment describing the tools was too long to send, causing DWC to disconnect
- Job progress information was returned too infrequently when simulating
- If a file was printed or simulated a second time, filament- and slicer-based print time estimates were not produced
- Slicer-based time estimates were produced even when simulating a file
- The original selected tool was not restored after simulating a file
- Bed heater settings were not written to resurrect.g was if there was also an active chamber heater
- When file resurrect.g was created due to a pause or power failure, settings for thermostatic fans were saved instead of settings for non-thermostatic fans
- The firmware would crash or behave unpredictably if in a 12864 display menu file an attempt was made to display an image at a position such that any row of the image was beyond the last row of the display
- [Duet 3 Mini] When a low PWM frequency (e.g. 10Hz) was used on a heater, then movement was sometimes disrupted causing sudden jerks. Heaters connected to OUT0 and OUT2 suffered from this but OUT1 did not. Even lower PWM frequencies (e.g. 5Hz) disrupted SD card access too.
- [Duet 3 Mini] M122 often reported communication timeouts with the TMC2209 drivers
- [Duet 3 Tool Board] It was not possible to update the bootloader over CAN (new bug in 3.3beta2)
- [Duet 3 MB6HC] The DotStar LED driver did not work because the brightness was always set to zero
- [Duet 3 Mini] 'state.atxPower' was always reported as 'false' in the object model after an M80 or M81 command
- [SAMMYC21] The STEP output for an external stepper driver did not work in 3.3beta2

RepRapFirmware 3.3beta2
=======================

Upgrade notes:
- Spindle management and control has been fully rewritten and now resembles better what NIST GCode standard proposes. See M950, M563, M3, M4 and M5 description in [GCode wiki](https://docs.duet3d.com/User_manual/Reference/Gcode) for details.
- If you are using `spindles[].active` or `spindles[].current` they will no longer be negative for counter-clockwise RPM but additionally carry a new field `spindle[].state` that will have one of the three values `stopped`, `forward` or `reverse` and need to be interpreted together.
- `spindles[].tool` has been replaced by `tool[].spindle` and reverses the assignment.
- G31 Cnnn (temperature coefficient) has been moved to G31 Tnnn to make C available as an axis (see new features below)
- The object model for the height map (move.compensation.probeGrid) has been changed, details TBA
- The object model for resonance compensation (move.daa) has changed, details TBA
- The height map file format has been extended. Height maps generated by earlier versions of RRF can still be loaded by this version, but height maps generated by this version of RRF cannot be loaded by earlier versions.
- RepRapFirmware no longer tries to work out what layer number is printing, and no longer provides an estimate of print completion time based on layer progress. The mechanism to work out the layer number failed in many cases, for example when the slicer used variable layer heights or printed multiple objects one at a time. The removal of these 200 lines of hard-to-maintain code has made more space available for other features on the older Duets that are tight on memory space. A consequence of this change is that DWC will no longer produce a layer chart if the gcode file being printer does not include layer number comments. For slicers that do not normally generate these comments (e.g. PrusaSlicer) it is usually possible to add a layer change script to generate them.
- [Duet 3 with expansion/tool boards] If you are upgrading from 3.3beta1 then you must upgrade the main board firmware first, then the expansion board firmware. This is because the 3.3beta1 main bo0ard firmware fetches expansion board firmware from /sys instead of /firmware.
- **Caution!** There have been some major internal changes in this release, so the risk of new bugs is higher than usual. Check basic operation of your machine before starting a print, and we suggest you do not leave your machine unattended during the first few prints. If your machine starts behaving strangely, if possible get a M122 report before rebooting it.

Known issues new in this release:
- M150 commands with X parameter are rejected, therefore you can only use the default LED strip type (NeoPixel, which is X1)
- M954 command does not work because the A parameter is rejected
- When using attached SBC, if an expression returned a string then under some conditions the string will not be returned and error message "unsupported type code 13" is generated

New features and changed behaviour:
- GCode meta commands now provide for creating local variables ('var' command) and global variables ('global' command), changing the values of variables('set' command), and parameters to macro files. These commands are not yet available in SBC mode. It is intended to report global variables in the object model, but this is currently not done. Also it is not yet possible to query whether a particular variable or parameter exists.
- M558 now accepts either one or two F values, e.g. F1000:300. If two values are provided, then when executing a G30 command with no P parameter an additional probe using the first speed will first be done to establish the approximate Z=0 position, followed by one or more probes (controlled by the A parameter) to establish Z=0 more precisely.
- When using an analog Z probe, the probing speed is no longer reduced when the probe is close to triggering. Use the new M558 facility to do fast-then-slow probing instead, if necessary.
- M568 has been repurposed as Set Tool Settings. It can be used to set tool offsets, tool temperatures and tool spindle RPM. G10 can still be used to set temperatures.
- Spindles can now be assigned to an arbitrary number of tools and each tool maintains its own spindle RPM value.
- M557 has been extended to allow defining a grid between an arbitrary axes pair, e.g. X-A and is no longer restricted to X-Y.
- G31 has been extended to allow setting offsets for all axes (except Z)
- M997 accepts a new parameter P"filename" to specify the filename to use for a firmware update. This can only be used when exactly one module is to be updated, i.e. it will not work with M997 S1:4
- M669 S and T parameters are now supported on all kinematics. This allows segmentation to be used on Cartesian, CoreXY etc. and linear delta kinematics, for the purpose of allowing faster response to pause commands, M220 etc.
- [Rotary Delta Kinematics] Auto calibration of rotary delta machines is supported experimentally
- M486 now returns an error message if you try to cancel or resume an unknown object
- Estimated print time provided by the slicer (using M73 commands if present) is now available, but not yet displayed by the current PanelDueFirmware.
- Estimated print completion time based on layer progress has been removed (see under Upgrade notes)
- M408 and rr_status no longer report first layer duration or first layer height
- Maximum step rates on Duet 2 WiFi/Ethernet, Duet 3 MB6HC, Duet 3 Mini and EXP3HC have been improved
- Maximum length of expressions passed from DSF to RRF has been increased from 100 to 256 characters
- When extracting file information, the support for Kiro Moto, Matter Control, Pathio and Fusion 360 slicers has been improved
- When executing G2 and G3 arc movement commands, the segments are finer than before
- The maximum number of tracked objects has been increased, and space for the object names is now allocated dynamically

Object model changes:
- The height map object move.compensation.probeGrid has been changed to allow for axes other than X and Y
- The resonance compensation object move.daa has been replaced by move.shaping to support more general input shaping. The members of move.shaping have not been finalised yet.
- Added move.queue to object model, describing the main and (if present) aux movement queues
- Added job.pauseDuration which is the total pause time since the job started
- Added job.timesLeft.slicer
- Added sensors[].probes[].speeds which is a 2-element array
- job.warmUpDuration is now flagged live
- job.layer is now only available if the GCode file being printed includes recognised layer number comments
- The following object model fields are now flagged as obsolete and will generate a warning when used:
    - sensors[].probes[].temperatureCoefficient (use temperatureCoefficients[0] instead)
    - sensors[].probes[].speed (use sensors[].probes[].speeds[1] instead)
    - move.compensation.probeGrid.(axis0, axis1, xMin, yMin, xMax, yMax, xSpacing, ySpacing) (use axes[], mins[], maxs[], spacings[] instead)
    - move.workspaceNumber (use move.workplaceNumber - 1 instead)
    - job.firstLayerDuration (it will always return null)
    - job.timesLeft.layer (it will always return null)

Bug fixes:
- M500 did not persist the M307 Inn value and thus making inverted heaters non-inverted after M501
- Pulsed filament monitors were active even when disabled by using S0 in the M591 command
- Rarely, a height map generated by G29 S0 could not be loaded by G29 S1 due to rounding error
- Most commands that took a pin name parameter did not accept an expression as the pin name
- G4 with zero delay did not wait for movement to stop
- G2/G3 commands with R parameter sometimes cause the job to abort
- If a simulation was aborted due to an error, motion sometimes occurred
- Some commands (e.g. M950) did not accept an expression when reading a pin name parameter
- When waiting for a heater to reach temperature with M109 there were no more updates sent to PanelDue
- [Duet Maestro] The encoder on a 12864 display didn't work [new bug in 3.3beta1]
- [Duet 2] Driver 11 connected to CONN_LCD did not work. It should now work provided that you have not configured a 12864 LCD.
- [Duet 3 with expansion/tool boards] Laser, rotating magnet and pulsed filament sensors connected to expansion boards were active even when disabled by using S0 in the M591 command
- [Duet 3 with expansion/tool boards] Under conditions of high movement density, a small number of motion commands might not be received by the expansion board. In 3.3beta 1 these were indicated by CAN send timeouts in the main board M122 report and nonzero CAN 'oos' error counts in the expansion board M122 report
- [Duet 3 with expansion/tool boards] The expansion board M122 report incorrectly recorded nonzero CAN 'bm' and 'wbm' error counts after executing G1 H1 or G1 H3 moves involving motors attached to expansion boards
- [Duet 3 with expansion/tool boards] Fixed most instances of send timeouts on Duet 3 and 3 Mini main boards
- [Duet 3 with expansion/tool boards] Fixed a race condition in the CAN driver that might result in delayed messages, or in rare cases loss of CAN communication

RepRapFirmware 3.3beta1
=======================

Changes listed here are since version 3.2.2. Changes that were originally listed here but were back-ported to release 3.2.2 are no longer described here.

Compatible firmware versions (all the same as in the RepRapFirmware 3.2.2 release):
- Duet Web Control 3.2.2
- Duet Software Framework 3.2.2 (for users with attached Single Board Computer)
- DuetWiFiServer 1.25

Upgrade notes:
- All extruders must be declared explicitly using M584. In previous firmware versions, one default extruder was assign to driver 3.
- Firmware files are now stored in folder /firmware of the SD card instead of /sys
- Unless you are running with an attached SBC, you must also upload the new Duetx_SDiap32_xxx.bin file for your board. Until you do, you will not be able to upgrade/downgrade from 3.3beta1 firmware to other versions. The new IAP files have the same names as the previous IAP files for RRF3.2 and 3.2.2 and will also work with those versions of RRF.
- [Duet 3 with expansion/tool boards] You must update the expansion and/or tool board firmware to 3.3beta1 also, otherwise movement and some other functions will not work. If you accidentally end up with firmware 3.3beta on a tool or expansion board and 3.2.x on the main board then the tool/expansion board will not achieve CAN sync with the main board; however it will still respond to some commands including M115, M122 and M997.
- For Duet 2, Duet 3 MB6HC and Duet Maestro, the hardware abstraction layer has been switched from CoreNG to CoreN2G. This is a major change, so there is a greater than usual chance that something has stopped working, e.g. an input or output pin might fail to work in a particular mode.

New features:
- M17 is implemented
- G17, G18 and G19 are now supported. Please test G18 and G19 carefully before using for real in CNC applications!
- Print time in GCode files sliced by IdeaMaker is now recognised
- Added M595 R parameter (thanks markmaker)
- Increased the number of build plate objects tracked from 32 to 40 on Duet 3 and 3 Mini
- [Duet 2] When using extended step timings (M569 T parameter), maximum step pulse rates are improved a little
- [Duet 3 Mini] M954 is partially implemented. A Duet 3 Mini used as an expansion board can support axis motors, extruder motors (but extruders with nonzero pressure advance has not been tested), thermistor, PT100 and thermocouple temperature sensors, GpIn and GpOut pins (including hobby servos). Heaters, fans, filament monitors, endstop switches, Z probes and other types of temperature sensor are not yet supported.
- [Duet 3 MB6HC] The maximum number of axes supported on Duet 3 MB6HC is increased to 15. Axis letters abcdefghijkl may be used in addition to XYZUVWABCD. Because GCode is normally case insensitive, these must be prefixed with a single quote character in GCode commands. For example, M584 'A1.2 would assign axis 'a' to driver 1.2, and G1 'A10 would move the 'a' axis to the 10mm or 10 degree position (or by 10mm or 10 degrees if in relative mode).
- [Duet 3] M122 now reports the peak CAN time sync message transmit delay
- [Duet 3 expansion/tool boards] Heater tuning is now implemented (M303) along with heater feedforward
- [Duet 3 with expansion/tool boards] Improved the accuracy of CAN clock synchronisation between main and expansion boards
- [Duet 3 expansion/tool boards] Increased maximum step rates on on tool and expansion boards, especially on EXP1XD boards
- [EXP1XD] All step pulses generated by the EXP1XD now have exactly the same step high time as set by M569. The first M569 T value (step high time) will be rounded up to the next multiple of 0.0833us subject to a minimum of 0.25us (previously it was rounded up to the next multiple of 1.33us). The remaining T values will be rounded up to the next multiple of 1.33us as before. The fourth T value (direction hold time from trailing edge of step pulse) can now be negative, down to minus the step-high time.
- [Duet 3 expansion/tool boards] M122 now reports CAN clock sync jitter, peak receive delay, steps commanded and steps generated.
- [SAMMYC21] The sample firmware for SAMMYC21 now sends a diagnostic report to the USB port if character D is received from the USB port

Bug fixes:
- It was not possible to delete a temperature sensor using M308 S# P"nil"
- When a sensor was configured on a CAN expansion board and M308 was subsequently used to create a sensor with the same number on a different board, the old sensor was not deleted
- [Duet 3 Mini] The stall detection sensitivity register was set incorrectly
- [Duet 3 Mini] DHT sensors did not work. DHT sensors on the Duet 3 Mini now require both an output pin and an input pin. Note, support for DHT11 is likely to be removed soon.
- [Duet 3 expansion/tool boards] Under certain conditions, moves could be omitted. We have only been able to reproduce this when using high step pulse rates.
- [Duet 3 expansion/tool boards] Under conditions of heavy load (e.g. a series of short moves at high step pulse rates), the board could stop responding to CAN commands and lose CAN sync
- [Duet + SBC] It was not possible to update PaneDue firmware using M997 S4

RepRapFirmware 3.01-beta3
=========================

Recommended compatible firmware:
- DuetWebControl 2.07
- DuetWiFiServer 1.23
- Duet Software Framework 1.2.4.0 (for Duet 3/Raspberry Pi users)

Upgrade notes:
- Object model property move.meshDeviation is renamed moved.calibration.meshDeviation
- In the M409 command and the rr_model HTTP command, the maximum depth is onw specified by letter d followed by a digit string, instead of just a digit string
- See also upgrade notes for 3.01beta1

Known issues and limitations:
- The new conditional GCode commands and expressions and parameters in GCode commands will not work on Duet 3 with a Raspberry Pi or other SBC attached, until this support has been added to Duet Software Framework
- If you try to report the entire object model using M409, the response may be too long to send and you may get a null response instead. For this reason, M409 without parameters now reports only the top-level property names as if parameter F"1" was used. Use M409 with a key string to drill down into them.
- The M587 command doesn't set up the access point password correctly, resulting in "Wrong password" reports when trying to connect to the access point
- if..elif GCode meta commands with multiple elif parts sometimes give rise to error messages "'elif' did not follow 'if'"
- When G32 true bed levelling fails (for example, because the correction required exceeds the limit), the initial and final deviation are left unchanged

New features and changed behaviour:
- More object model fields have been added

Bug fixes since 3.01-beta2:
- If you tried to access a string-valued field of the object model from a GCode command or meta command, the # operator was always applied to it automatically
- If you used an object model variable beginning with g, m or t in an expression within a regular GCode command, and there was a space or tab character immediately before that letter, then after executing the command the parser would try to interpret that variable name as a new command, resulting in an error message
- On Duet 3 if you executed 2 consecutive G1 H2 moves that involved only motors on expansion boards, the firmware crashed with a memory protection fault
- A fan that hadn't explicitly been configured using M106 with some parameter other than P or S was reported to DWC as being non-controllable

RepRapFirmware 3.01beta2
========================

Recommended compatible firmware:
- DuetWebControl 2.06
- DuetWiFiServer 1.23
- Duet Software Framework 1.2.3.0 (for Duet 3/Raspberry Pi users)

Upgrade notes:
- See upgrade notes for 3.01beta1

Known issues and limitations:
- If you try to access a string-values field of the object model from a GCode command or meta command, the # operator is always applied to it automatically 
- The new conditional GCode commands and expressions and parameters in GCode commands will not work on Duet 3 with a Raspberry Pi or other SBC attached, until this support has been added to Duet Software Framework
- If you try to report the entire object model using M409, the response may be too long to send and you may get a null response instead. For this reason, M409 without parameters now reports only the top-level property names. Use M409 with a key string to drill down into them.

New features and changed behaviour:
- Many new object model fields have been added
- M409 now allows a number to be included in the flags field. This is the maximum depth to which the object model tree will be reported. It defaults to 1 if the key string is empty, otherwise to a large number.

Bug fixes:
- Object model properties move.initialDeviation, move.calibrationDeviation.mean and move.meshDeviation.mean were inaccessible
- Equality between floating point numbers gave the wrong result
- Function calls in GCode meta commands didn't work unless extra brackets were used
- If a GCode line was too long after stripping line numbers, leading white space and comments, the firmware restarted instead of reporting an error
- When an under-voltage event occurs, all axes are now flagged as not homed
- The maximum step rate possible was reduced in earlier RRF3 releases. Some of that loss has been restored.

RepRapFirmware 3.01beta1
========================

Recommended compatible firmware:
- DuetWebControl 2.06
- DuetWiFiServer 1.23
- Duet Software Framework 1.2.2 (for Duet 3/Raspberry Pi users)

Upgrade notes:
- You cannot upgrade a Duet WiFi, Ethernet or Maestro direct to this release from RRF 1.x or 2.x because the firmware binary is too large for the old IAP. You must upgrade to version 3.0 first, then from 3.0 you can upgrade to this release.
- [Duet 2] and [Duet Maestro] If upgrading a Duet 2 WiFi/Ethernet/Maestro from the 3.0 release, note that default fans are no longer created. Unless your config.g file already used M950 to create the fans explicitly, add commands M950 F0 C"fan0", M950 F1 C"fan1" and M950 F2 C"fan2" to config.g before your M106 commands. Likewise, default endstop switches are not set up, so you will need to set up X and Y endstops (and Z if needed) explicitly, using one M574 line for each, and specifying the port name. Example: M574 X1 S1 P"xstop".

Limitations:
- The new conditional GCode commands and expressions and parameters in GCode commands will not work on Duet 3 with a Raspberry Pi or other SBC attached, until this support has been added to Duet Software Framework

New features and changed behaviour:
- The **if**, **elif**, **else**, **while**, **break**, **continue**, **echo** and **abort** GCode meta commands are implemented, along with expression evaluation. See https://docs.duet3d.com/en/User_manual/Reference/Gcode_meta_commands.
- M409 and a corresponding HTTP call rr_model have been added, to allow parts of the object model to be queried
- Parts of the RepRapFirmware Object Model have been implemented. Values can be retrieved from the OM within GCode command parameters, by M409, and by the new rr_model HTTP command. See https://github.com/Duet3D/RepRapFirmware/wiki/Object-Model-Documentation.
- The MakeDirectory and RenameFile local SD card functions now create the full path recursively if necessary
- The rr_connect message returns additional field "apiLevel":1 if it succeeds. This can be used as an indication that the rr_model command is supported.

Bug fixes:
- When the C (temperature coefficient) parameter was used in the G31 command, if the temperature could not be read from the sensor specified in the H parameter then the error message was not clear; and it didn't allow time for the sensor to become ready in case it had only just been configured.
- The M917 command didn't work on Duet 3 and Duet Maestro.
- Fixed two instances of possible 1-character buffer overflow in class OutputBuffer
- If no heaters were configured, one spurious heater was reported in the status response
- [Delta Kinematics] On delta printers, M564 S0 didn't allow movement outside the print radius defined in M665
- On Duet 3 with attached SBC, when a job was paused and then cancelled, a spurious move sometimes occurred

RepRapFirmware 3.0beta12
========================
Recommended compatible firmware:
- Duet Web Control 2.0.4
- DuetWiFiServer 1.23
- DuetSoftwareFramework 1.1.0.5

Feature changes since beta 11:
- Duet 3 0.6 and 1.0: pin io8.out is no longer PWM-capable because of a resource clash. If you have connected a BLTouch to IO8, please move it to IO7 and adjust config.g accordingly.
- Duet 3 all revisions: improved the temperature reading accuracy at low temperatures for thermistors connected to the main board (typically it used to read several degrees low)
- Duet 3 all revisions: M308 L and H parameters are supported for thermistors and PT1000 sensors connected to the main board. They should only be used if you have suitable fixed resistors to use for calibration.
- DHT sensors are now supported (thanks wilriker)
- M115 P parameter is now only implemented on those builds that support multiple board types, and only when running config.g at startup
- M500 now accepts optional P10 parameter to force it to save the G10 tool offsets (thanks wilriker). It can be combined with P31 by using M500 P10:31.

Bug fixes:
- Duet 3 0.6 and 1.0: PWM output on io4.out and io5.out now works
- Duet 3 0.6 and 1.0: pin io6.out was incorrectly marked as PWM-capable
- Duet 3 all revisions: Driver 5 on main board didn't generate temperature warnings
- Duet 3 all revisions: updating expansion boards didn't work when running in standalone mode if the USB port was connected to a PC but no terminal emulator was running
- Duet 3 all revisions: the drivers are no longer shut down when VIN exceeds 29V
- In beta 11, control of BLTouch probes was unreliable because of glitches on the control output pin
- Homing sometimes didn't work, especially when endstops switches were already triggered at the start of the homing move
- M308 S# with no other parameters didn't report the sensor details
Known issues:

- Duet 3 all revisions: file uploading via the local Ethernet port is unreliable (this is the case in previous firmware versions too). To guard against this, always enable CRC checking in DWC 2.0.4.
- Extruder stall detection (G1 H1 E moves) is not implemented
- Stall detection endstops don't work properly if you home multiple axes at the same time