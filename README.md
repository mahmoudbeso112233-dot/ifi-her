# IFI-HER: low-light image enhancement in the browser

A single-page demo of the method in

> M. S. Ragavendirane and S. Dhanasekar, "Low-Light Image Enhancement via New Intuitionistic Fuzzy Generator-Based Retinex Approach," *IEEE Access*, vol. 13, pp. 38454-38469, 2025. doi:10.1109/ACCESS.2025.3545258

Everything runs in the page with plain JavaScript on a canvas: no server, no libraries, no upload. Drop a photo, and the page shows the photo before and after side by side.

## Steps

1. Normalize the brightness channel to [0, 1].
2. Build the intuitionistic fuzzy image with the new fuzzy generator.
3. Split light and reflectance in the log domain (Retinex).
4. Equalize the light only, then add the reflectance back.
5. Try 100 values of phi and keep the result with the highest entropy.
6. Defuzzify back to 8 bits, and apply the gain to the colour channels.

## Use

Open `index.html` in any browser, on a laptop or a phone. It works offline.

The page is a port of a Python version (Gradio app). Two changes for the browser: the Gaussian blur is done as three box passes, and the image is processed at up to 1600 px on its long side.
