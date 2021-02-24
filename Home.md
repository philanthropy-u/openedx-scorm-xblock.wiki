# SCORM XBlock Configuration Issues and their solutions for setup on local machine

We need to install openedx-scorm-xblock on both lms and studio container. After installing using following configurations in lms.envs.json and cms.envs.json

```
"XBLOCK_SETTINGS": {},
"X_FRAME_OPTIONS": "SAMEORIGIN"
```

Create shareable volume for SCORM course on both LMS and studio. We have a [devstack branch](https://github.com/philanthropy-u/devstack/tree/SCORM-master) that is already doing that, either pull that branch or if you would like following are small steps you can follow to create shareable volume.





