#### This document describes the necessary steps required to access the Web Administration for Feature Flags

1. Fork or checkout the project
2. This project packages a custom Apache Felix with all the necessary bundles required to run feature flags
3. You need to build both the core and web bundles
4. Execute `mvn clean install -Dgpg.skip` in the top project folder 
5. This will build both the bundles (core and web)
6. Copy both the built jars from their respective target folders
7. Paste the bundles in `bundle` directory (`forked-directory-location\feature-flags-osgi/felix-distro/felix-framework-5.6.8-packaged-for-feature-flags`)
8. Open Console
9. Execute `cd forked-directory-location\feature-flags-osgi/felix-distro/felix-framework-5.6.8-packaged-for-feature-flags`
10. `java -jar bin/felix.jar`
11. Open browser and access `http://ip_address//featureflags/page/index.html`

<img width="1429" alt="1" src="https://user-images.githubusercontent.com/13380182/32115834-a09260b6-bb48-11e7-8da1-5cac76baf5b0.png">
<img width="1430" alt="2" src="https://user-images.githubusercontent.com/13380182/32115835-a0ba4432-bb48-11e7-8eb0-1bb0b7ec7263.png">
<img width="1432" alt="3" src="https://user-images.githubusercontent.com/13380182/32115836-a0e47fea-bb48-11e7-8ffc-dd63480aba62.png">
<img width="1432" alt="4" src="https://user-images.githubusercontent.com/13380182/32115837-a1138af6-bb48-11e7-9a8e-3095bf18e7be.png">