# SPHERES frames of reference

There are a couple of important frames of reference to keep in mind re SPHERES operations.



## SPHERES body frame of reference

The SPHERES fixed body frame is shown in the following figure. The +X axis points in the direction of the expansion port, +Z in the direction of the the pressure knob, and +Y completes the right-hand system. The origin is located at the **geometric center** of the SPHERES.

![sphBFoR][sphBFoR]



## International Space Station (ISS) facilities

The following picture shows the orientation of the ISS's frame of reference with respect the test volume. The location of the SPHERES ultrasound beacons is also shown. The origin of such frame of reference is the middle of the `2x2x2 [m]` volume.

![issBeacons][issBeacons]



## VERTIGO Optics Mount

The picture below shows the pose from body frame to left stereo camera frame. Note that here the CG is assumed to vary only along the SPHERES x-axis. The x-axis CG offset value 0.025m is the value which was used in the acquisition of many of the global metrology datasets. However, the CG was also calculated as: [ 0.00471 −0.000781 0.00166 ]' m [Eslinger MSc] (this is not used here). The position of the camera in the SPHERES geometric frame was defined in MIT_P3411 gspVERTIGO_2SatPaths.c as [0.045 0.030 0.234]' m.

![PBtoC_OM][PBtoC_OM]



## OpenCV Image

![opencvFoR][opencvFoR]



[//]: # (media)     
                                                     
[issBeacons]: https://raw.githubusercontent.com/tonioteran/spheres-iss-data/master/diagrams/issBeacons.png
[sphBFoR]: https://raw.githubusercontent.com/tonioteran/spheres-iss-data/master/diagrams/sphBodyFoR.png
[PBtoC_OM]: https://raw.githubusercontent.com/tonioteran/spheres-iss-data/master/diagrams/PBtoC_VERTIGO.png
[opencvFoR]: https://raw.githubusercontent.com/tonioteran/spheres-iss-data/master/diagrams/OpenCVFoR.png

