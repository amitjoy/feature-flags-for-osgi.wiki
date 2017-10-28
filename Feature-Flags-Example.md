#### This document describes the necessary steps required to use the example bundle

1. Fork or checkout the project
2. This project packages a custom Apache Felix with all the necessary bundles required to run feature flags
3. You need to build the core, web and example bundles
4. Execute `mvn clean install -Dgpg.skip` in the top project folder 
5. This will build all the bundles (core, web and example)
6. Copy all the built jars from their respective target folders
7. Paste the bundles in `bundle` directory (`forked-directory-location\feature-flags-osgi/felix-distro/felix-framework-5.6.8-packaged-for-feature-flags`)
8. Open Console
9. Execute `cd forked-directory-location\feature-flags-osgi/felix-distro/felix-framework-5.6.8-packaged-for-feature-flags`
10. `java -jar bin/felix.jar`
11. Open browser and access `http://ip_address//featureflags/page/index.html`
12. If you click on `About` menu, you will see a pop up saying that the feature is not enabled
13. Create a feature with the name of `feature.example` and enable it
14. Now clicking on `About` menu will show another pop up with an image