## Underwater Photogrammetry Concepts 🌊

POSER is designed to introduce users to the critical aspects of underwater photogrammetry. These concepts form the foundation for capturing accurate, high-quality underwater images and 3D reconstructions.

### 1. **Refraction and Ports** 🔬
Refraction plays a significant role in underwater imaging, as the interface between air, water, and the camera's port distorts light paths. POSER simulates the following port types to study their effects on image geometry and focus:
- **Flat Ports:** Cause light to bend, introducing distortions and chromatic aberrations, especially near the image edges. They are modeled with the Index of Refraction (IOR) for air, glass, and water.

<p float="left">
  <img src="https://github.com/GEOSS-UNISS/POSER/blob/main/Wiki/Images/image11.png" height="200" />
  <img src="https://github.com/GEOSS-UNISS/POSER/blob/main/Wiki/Images/image12.png" height="200" />
  <img src="https://github.com/GEOSS-UNISS/POSER/blob/main/Wiki/Images/image13.png" height="200" />
</p>

- **Dome Ports:** Minimize distortion but create field curvature, impacting image sharpness across the frame. The entrance pupil (EP) positioning is crucial for avoiding misalignments that degrade image quality.

<p float="left">
  <img src="https://github.com/GEOSS-UNISS/POSER/blob/main/Wiki/Images/image14.png" height="200" />
  <img src="https://github.com/GEOSS-UNISS/POSER/blob/main/Wiki/Images/image15.png" height="200" />
  <img src="https://github.com/GEOSS-UNISS/POSER/blob/main/Wiki/Images/image16.png" height="200" />
</p>

- **Cylindrical Ports:** Commonly used in small ROVs (Remotely Operated Vehicles), cylindrical ports introduce more complex distortions such as astigmatism and field curvature.

<p float="left">
  <img src="https://github.com/GEOSS-UNISS/POSER/blob/main/Wiki/Images/image17.png" height="200" />
  <img src="https://github.com/GEOSS-UNISS/POSER/blob/main/Wiki/Images/image18.png" height="200" />
  <img src="https://github.com/GEOSS-UNISS/POSER/blob/main/Wiki/Images/image19.png" height="200" />
</p>

| SIFT                                                  | DISK                                                    | IMAGES ORIENTATION                                        | DENSE WITH ROMA                                     |
| ----------------------------------------------------- | ------------------------------------------------------- | --------------------------------------------------------- | --------------------------------------------------- |
| <img src='docs/assets/matches_sift.gif' height="100"> | <img src='docs/assets/matches_joined.gif' height="100"> | <img src='docs/assets/orientation_deep.gif' height="100"> | <img src='docs/assets/roma_dense.gif' height="100"> |

| SIFT                                                  | SUPERGLUE                                                 |
| ----------------------------------------------------- | --------------------------------------------------------- |
| <img src='docs/assets/temple_rsift.gif' height="165"> | <img src='docs/assets/temple_superglue.gif' height="165"> |

POSER allows users to experiment with these port types and evaluate their impact on image accuracy and quality. The simulation also considers the effect of refraction on 3D reconstructions in underwater environments.

### 2. **Water Turbidity and Contrast** 🌫️
Water quality has a direct influence on image clarity, contrast, and color. In underwater photogrammetry, light scattering and absorption reduce image resolution and introduce color casts. POSER simulates these effects:
- **Scattering and Backscattering:** Affect the contrast and clarity of underwater images. The more turbid the water, the lower the contrast due to light diffusion.
- **Selective Wavelength Absorption:** Water absorbs different light wavelengths at varying rates, leading to color shifts. For example, blue hues dominate in tropical waters, while green hues are more common in lake environments.

<p float="left">
  <img src="https://github.com/GEOSS-UNISS/POSER/blob/main/Wiki/Images/image20.png" width="400" />
  <img src="https://github.com/GEOSS-UNISS/POSER/blob/main/Wiki/Images/image21.png" width="400" />
</p>
<p float="left">
  <img src="https://github.com/GEOSS-UNISS/POSER/blob/main/Wiki/Images/image22.jpeg" width="400" />
  <img src="https://github.com/GEOSS-UNISS/POSER/blob/main/Wiki/Images/image23.jpeg" width="400" />
</p>

*Example of reduced contrast due to wavelength selective absorption and scattering.*

By simulating these effects, POSER helps users understand how water quality impacts underwater imagery and teaches methods to adjust camera settings for better image acquisition.

### 3. **Water Caustics** 💧
Water caustics are dynamic light patterns created when light refracts and reflects at the water surface or underwater objects. These caustics can affect image accuracy and distortions, especially in shallow waters. POSER includes:
- **Simulating Sunlight and Artificial Light Caustics:** Caustic patterns are generated based on water surface movement or reflections from nearby objects.
- **UAV and ROV Surveys:** In shallow water surveys, particularly with UAVs or ROVs, caustics introduce image distortions, making accurate photogrammetric measurements more difficult.

Users can adjust the water environment and lighting conditions in POSER to observe how water caustics affect underwater and through-water imaging.

### 4. **Camera Calibration** 📷
Camera calibration is essential for accurate photogrammetric measurements. POSER allows users to practice calibrating different cameras, including those with flat, dome, and cylindrical ports. Key calibration concepts include:
- **Interior and Additional Calibration Parameters:** Test the impact of different camera configurations on calibration accuracy, including focal length, lens distortion, and sensor alignment.
- **Checkerboard and 3D Calibration Objects:** Perform calibration using traditional planar checkerboards or 3D test objects to fine-tune camera parameters for underwater use.
- **Systematic Errors:** Simulate and analyze the systematic errors introduced by unmodeled refractive effects, such as entrance pupil misalignment or non-optimal camera setups.

POSER provides an interactive platform to experiment with calibration methods, assess image quality, and understand how underwater environments influence camera performance.

---

Understanding these underwater photogrammetry concepts is vital for producing high-accuracy, distortion-free 3D models from underwater images. POSER offers a hands-on approach to mastering these essential skills.