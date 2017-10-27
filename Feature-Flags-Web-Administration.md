#### This document describes the necessary steps required to access the Web Administration for Feature Flags

1. Fork or checkout the project
2. This project packages a custom Apache Felix with all the necessary bundles required to run feature flags
3. You need to build both the core and web bundles
4. Execute `mvn clean install -Dgpg.skip` in the top project folder 
5. This will build both the bundles (core and web)
6. Copy both the built jars from their respective target folder
7. Paste the bundles in `bundle` directory (`forked-directory-location\feature-flags-osgi/felix-distro/felix-framework-5.6.8-packaged-for-feature-flags`)
8. Open Console
9. Execute `cd forked-directory-location\feature-flags-osgi/felix-distro/felix-framework-5.6.8-packaged-for-feature-flags`
10. `java -jar bin/felix.jar`
11. Open browser and access `http://ip_address//featureflags/page/index.html`