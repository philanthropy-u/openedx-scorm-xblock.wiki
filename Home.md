# SCORM XBlock Configuration Issues and their solutions for setup on local machine

We need to install openedx-scorm-xblock on both lms and studio container. After installing using following configurations in lms.envs.json and cms.envs.json

```
"XBLOCK_SETTINGS": {},
"X_FRAME_OPTIONS": "SAMEORIGIN"
```

Create shareable volume for SCORM course on both LMS and studio. We have a [devstack branch](https://github.com/philanthropy-u/devstack/tree/SCORM-master) that is already doing that, either pull that branch or if you would like, you can create shareable volume.

In devstack/docker-compose.yml add following code changes.
1. Add `scorm-volume:/edx/var/edxapp/uploads/scorm` in volume of lms service
2. Add `scorm-volume:/edx/var/edxapp/media/scorm` in volume of studio service
3. Add `scorm-volume` in volumes at end of file.

Where `scorm-volume` is the name of your new volume and it could be anything but must be persisted across all changes.

One minor issue that you could face is that you `SCORM zip package` might no work on SCORM xblock. I face that issue on MacOS, this is because when I create zip file MacOS creates some folder inside zip and our xblock wouldn't recognize this zip s valid SCORM package. For that either use online zip converter or use some third party zipping software.








