# LayerLab

[**Open the simulator →**](https://jayshane610.github.io/layerlab/)

Explore how Bambu Lab filaments, print orientation, walls and infill affect the strength of a 3D print. Start with a sample part or open your own STL. Click the model to place supports and apply force, weight, twist or bending.

[![LayerLab showing a PLA bar bending under a 170 N load, with the weakest point marked near the support and six infill patterns compared below.](assets/layerlab-simulator.png)](https://jayshane610.github.io/layerlab/)

*At 170 N, the model predicts 9.5 mm of movement. The view magnifies the bend 5×.*

## Try a first test

1. Start with the default bar and select **Load until it breaks**. Watch where the part fails and note the break load.
2. Select **Rebuild**, then change the print orientation from **Flat** to **Upright**.
3. Repeat the test with the same supports and load direction. Compare the break loads to see how layer direction affects strength.

**Deformation** magnifies visible movement only. Choose **1×** to see the predicted bend at the part’s scale.

Use the estimates to compare print settings. They cannot establish a safe working load for a real part.

## Run offline

Download [`index.html`](https://raw.githubusercontent.com/jayshane610/layerlab/main/index.html) and open it in Chrome or Edge with WebGL 2 enabled. STL files are processed in your browser.
