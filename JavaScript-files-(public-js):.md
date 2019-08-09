1. Counter.js : contains `counter` constructor function and its related code.
2. Node.js : contains `node` constructor function and its related code.<br>
_note:_ There is another `layoutNode` element used to represent node elements inside layout mode. The element can be found in layout.js file.
3. Plot.js : contains code that plots the output of elements that are assigned a `flag` element.
4. Quin_McCluskey.js : contains the algorithm used for Combinational Analysis.
5. RGBLedMatrix.js : contains `RGBLedMatrix` constructor function and its related code.
6. SAP_DATA.js : a backup file for some data, _skip it_.
7. UX.js : contains code controlling the UX also the listeners that affect the UX.
8. canvas2svg.js : A low level canvas to SVG converter. Uses a mock canvas context to build an SVG document.
9. canvasApi.js : contains a customized API for most of the functions defined for HTML standard `canvas`. <br>
_note:_ Don't use standard `canvas` functions as they will produce errors related to zoom and DPR.
10. combinationalAnalysis.js : ??????????
11. data.js : contains code related to project/circuit saving, deleting, loading and downloading them.
12. eeprom.js : contains `EEPROM` constructor function and its related code.
13. embed.js : contains helper functions for when circuit is embedded.
14. embedListeners.js : contains listeners used when circuit is embedded.
15. engine.js : contains the engine of the simulator, code responsible for updating and rendering the simulation.  
16. engine_old.js : contains previously used code for engine, to be deleted.
17. eventQueue.js : The implementation of the `Queue` data structure used by the engine for simulation.
18. grading.js : contains code related to grading of assignment, mainly listeners that send AJAX requests with given data.
19. layout.js : contains code related to layout mode including: update, render, buffer and node.
20. listeners.js : contains most of listeners related to `simulationArea`/`canvas` component. 
21. **logix.js** : _a vital file_ contains the global variables, code for setting up the environment, `CircuitElement` and `Scope` constructor functions.
22. metadata.json : contains metadata about elements and their catagories.
23. miniMap.js : code responsible for drawing the mini-map scaling the simulation area.
24. modules.js : _a vital file_ contains the implementation for most of the elements.
25. pace.js : ????????????????
26. ram.js : contains `Ram` constructor function and its related code.
27. restrict_elements.js : code related to identifying and displaying a list of restricted element for an assignment. ????
28. sequential.js : _a vital file_ contains code for sequential elements.
29. subcircuit.js : code for `Subcircuit` element - a circuit embedded in another circuit.
30. test.js : a backup file for testing, _skip it_.
31. testBench.js : contains `test bench` constructor function and its related code.
32. time.js : code for handling date and time formats.
33. utils.js : general helper functions.
34. Verilog.js : code for handling Verilog data.
35. wire.js : code for `wire` constructor function and its related code.