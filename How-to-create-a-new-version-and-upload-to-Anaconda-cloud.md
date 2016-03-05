1. Make sure you set an environment variable "OGUSA_PACKAGE_DIR" for where you want to keep the temporary packages before uploading

2. At the top of the directory, execute `./version_and_release.sh X.X.X` where "X.X.X" is the version number (and git tag) for the new release

3. Execute `anaconda whoami` to make sure you are the desired user logged in the your Anaconda Cloud account

3. Next execute "./upload.sh X.X.X" to upload the built packages to the ospc channel.