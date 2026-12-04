# System overview, study r2

Open system_overview.kicad_sch separately. The existing input filter is preserved in ../input_filter/.
This is a logical block reconstruction, NOT a full detailed schematic and NOT a linked hierarchical project.
All Study block pins are artificial identifiers; original connector/IC pin numbers are not reproduced.

## Confirmed from uploaded image
- Filter V_N connects by top-level net VN to input voltage sensing V_N_Meas.
- Output voltage sensing port V_N connects to VBUSN; it is NOT the input-filter V_N.
- PE, VN, VBUSM and VBUSN must remain distinct.
- Title says 3Wire / 4Wire / 5Wire input. Actual external neutral use needs wiring confirmation.

## Omitted / pending
Connector pin mapping, C1, DNP auxiliary U1, EVM hardware internals, and all functional-block internals are omitted.
Current-sense/power/control logical connections are transcribed as block ports, not actual circuit components.
RSH reference labels require source-detail confirmation before hardware use.

## Validation
Generated-text parentheses are balanced. Critical net records were checked against the uploaded top-level image.
KiCad open, ERC, and exported-netlist validation have NOT been run.

## Next edit
Provide MCU011A_SensingInputVoltage.SchDoc page (image or PDF), then add a detailed sensing_input_voltage.kicad_sch.
After compatible hierarchical labels are added, replace the overview filter/sensing symbols with real child sheets.
Do not paste a second document after a .kicad_sch closing parenthesis.
