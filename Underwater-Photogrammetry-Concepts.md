## Underwater Photogrammetry Concepts 🌊

The refractive effects introduced by water and the ports used in the waterproof housings are among the most important differences encountered in underwater photogrammetry with respect to terrestrial and aerial photogrammetry. These affect the geometry of recorded images and thus may strongly influence the accuracy of 3D measurements. 
POSER is designed to introduce users to the critical aspects of underwater photogrammetry. These concepts form the foundation for capturing  high-quality underwater images and deliver accurate 3D reconstructions.

POSER builds upon first experiences made in Giuseffi (2020), adding rigorous yet flexible modelling of water-air-glass interfaces in Blender as described in Nakath et al. (2022) (see also [GEODT: An Optical Digital Twin for Underwater Photogrammetry](https://git.geomar.de/david-nakath/geodt)) and further extending the analyses to optical aberrations.

### 1. **Refraction and Ports** 🔬
Refraction plays a significant role in underwater imaging, as the interface between air, water, and the camera's port deflects light paths. POSER simulates the following port types to study their effects on image geometry, focus, and image aberrations:

- **Flat Ports:** Cause light to bend, introducing pincushion distortions, chromatic aberrations and astigmatism, especially near the image edges for wide angle lenses. They reduce the field of view (FOV) of the camera that is limited by total internal reflection (maximum value of about 97 degrees).

- **Dome Ports:** When correctly set up do not introduce image distortions and keep the field of view of the lens unchanged but suffer from Petzval field curvature, impacting image sharpness especialy at the corners. The entrance pupil (EP) of the lens must be concentric to the center of the spherical surface to minimize the effect of refraction.

- **Cylindrical Ports:** Sometimes used in small ROVs (Remotely Operated Vehicles), cylindrical ports introduce more complex distortions and aberrationis such as astigmatism, field curvature, and affine.                   


|Flat (EP off the planar surface)|<img src="https://github.com/GEOSS-UNISS/POSER/blob/main/Wiki/Images/image11.png" height="150" />|<img src="https://github.com/GEOSS-UNISS/POSER/blob/main/Wiki/Images/image12.png" height="150" />|<img src="https://github.com/GEOSS-UNISS/POSER/blob/main/Wiki/Images/image13.png" height="150" />|
|-|-|-|-|
|Dome (EP uncentered Backward)|<img src="https://github.com/GEOSS-UNISS/POSER/blob/main/Wiki/Images/image14.png" height="150" />|<img src="https://github.com/GEOSS-UNISS/POSER/blob/main/Wiki/Images/image15.png" height="150" />|<img src="https://github.com/GEOSS-UNISS/POSER/blob/main/Wiki/Images/image16.png" height="150" />|
|Cylinder (EP off-axis forward)|<img src="https://github.com/GEOSS-UNISS/POSER/blob/main/Wiki/Images/image17.png" height="150" />|<img src="https://github.com/GEOSS-UNISS/POSER/blob/main/Wiki/Images/image18.png" height="150" />|<img src="https://github.com/GEOSS-UNISS/POSER/blob/main/Wiki/Images/image19.png" height="150" />|


POSER allows users to experiment with these port types and evaluate their impact on image accuracy and quality. The simulation also considers the effect of refraction on 3D reconstructions in underwater environments.

### 2. **Water Turbidity and Contrast** 🌫️
Water quality has a direct influence on image clarity, contrast, and color. In underwater photogrammetry, light scattering and absorption reduce image resolution and introduce color casts. POSER simulates these effects:
- **Scattering and Backscattering:** Affect the contrast and clarity of underwater images. The more turbid the water, the lower the contrast due to light diffusion.
- **Selective Wavelength Absorption:** Water absorbs different light wavelengths at varying rates, leading to color shifts. For example, blue hues dominate in tropical waters, while green hues are more common in lake environments.

|<img src="https://github.com/GEOSS-UNISS/POSER/blob/main/Wiki/Images/image20.png" width="400" />|<img src="https://github.com/GEOSS-UNISS/POSER/blob/main/Wiki/Images/image21.png" width="400" />|
|-|-|
|<img src="https://github.com/GEOSS-UNISS/POSER/blob/main/Wiki/Images/image22.jpeg" width="400" />|<img src="https://github.com/GEOSS-UNISS/POSER/blob/main/Wiki/Images/image23.jpeg" width="400" />|

*Example of reduced contrast due to wavelength selective absorption and scattering.*

By simulating these effects, POSER helps users understand how water quality impacts underwater imagery and teaches methods to adjust camera settings for better image acquisition.

### 3. **Water Caustics** 💧
Water caustics are dynamic light patterns created when light refracts and reflects at the water surface or underwater objects. These caustics can affect image accuracy and distortions, especially in shallow waters. POSER includes:
- **Simulating Sunlight and Artificial Light Caustics:** Caustic patterns are generated based on water surface movement or reflections from nearby objects.
- **UAV and ROV Surveys:** In shallow water surveys, particularly with UAVs or ROVs, caustics introduce image distortions, making accurate photogrammetric measurements more difficult.

Users can adjust the water environment and lighting conditions in POSER to observe how water caustics affect underwater and through-water imaging.

|<img src="https://github.com/GEOSS-UNISS/POSER/blob/main/Wiki/Images/image29.png" height="550" />|
|-|

*Simulation of an image of a shallow underwater archeological site with Roman columns generated through the water as if the image was acquired by a UAV. The image displays typical distortions and water caustics caused by waves.*




### 4. **Camera Calibration** 📷
Camera calibration is essential for accurate photogrammetric measurements. POSER allows users to practice calibrating different cameras, including those with flat, dome, and cylindrical ports. Key calibration concepts include:
- **Interior and Additional Calibration Parameters:** Test the impact of different camera configurations on calibration accuracy, including focal length, lens distortion, and sensor alignment.
- **Checkerboard and 3D Calibration Objects:** Perform camera calibration using traditional planar checkerboards or 3D test objects to determine camera parameters for underwater use.
- **Systematic Errors:** Simulate and analyze the systematic errors introduced by unmodeled refractive effects, such as entrance pupil misalignment or non-optimal camera setups.

POSER provides an interactive platform to experiment with calibration methods, assess image quality, and understand how underwater environments influence camera performance.

---

Understanding these underwater photogrammetry concepts is vital for producing high-accuracy, distortion-free 3D models from underwater images. POSER offers a hands-on approach to mastering these essential skills.