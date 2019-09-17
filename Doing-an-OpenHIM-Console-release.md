1. [Dev machine] Bump the version code in these files, commit and push
    * package.json
    * package-lock.json
    * app/config/default.json

2. [Dev machine] Build the production code
    * `npm run-script build:prod`

3. [Dev machine] Create deployment artefact/s
    * tar/zip:
        ```
        cd dist
        zip -r ../../openhim-console-vX.Y.Z.zip .
        tar -cvf ../../openhim-console-vX.Y.Z.tar .
        cd ../..
        gzip openhim-console-vX.Y.Z.tar
        ```
    * rpm (uses Docker for build):
        ```
        cd packaging
        ./build-docker-centos-rpm.sh X.Y.Z
        ```

4. [Dev machine] Create and push a tag with new version number
    * `git tag -a vX.Y.Z`
    * `git push --follow-tags`

5. [GitHub/releases] Create a draft release using the newly-created tag
    * Include the release notes
    * Attach build artefacts (tar/zip/rpm)
    * Publish the release

6. [Dev machine] Configure DockerHub autobuild to trigger off openhim-docker commits
    * Clone openhim-docker repo from GitHub
    * Create a new branch off `console` branch for vX.Y
        * For a patch release, use the latest version number
        * For a major/minor release, bump the version number
    * Create folder for vX.Y and copy Dockerfile from previous version
    * Update version string in new Dockerfile, commit and merge  
    * Create a tag vX.Y for this release
        * Type: Tag
        * Name: {branch name}-{new release version}, i.e. console-v1.0.0
        * Dockerfile location: {Name of the newly created folder}
        * Docker Tag Name: release version, i.e. 1.0.0

7. [openhim.org] Write a blog post on openhim.org that includes the release notes
