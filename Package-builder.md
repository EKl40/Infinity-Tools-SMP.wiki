At the root of the repository, a file named '_createPackage.bat' can be found. It may be used to automatize the creation of the package file directly from the repository (i.e. for [nightly releases](./Nightly-releases)). Final users should never need to use it, just download the [nightly files provided](./Nightly-releases).

It's usage is pretty straightforward, just follow the instructions on the CMD window:
![image](https://user-images.githubusercontent.com/83307074/236962775-bde748ac-e4d7-43b3-8dd8-c066f510f639.png)

The package will be created in a subfolder, named according to the SMP script, at '.\packages\...'. To create the zip file, 7z is used by default. Binaries should be provided along the repository, otherwise download it by yourself or manually zip the package folder. Further documentation can be found on the '.bat' file.

![image](https://user-images.githubusercontent.com/83307074/236963078-2cd4ab6e-0c34-426d-a7f7-86e33da25a11.png)

The '.bat' script works on any system -with CMD/Batch support- from Windows Vista onward. It should work fine on Wine too.