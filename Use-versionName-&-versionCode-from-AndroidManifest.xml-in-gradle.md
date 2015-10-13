build.gradle:

import com.android.builder.core.DefaultManifestParser

defaultConfig {
    def manifestParser = new DefaultManifestParser()

    versionName = manifestParser.getVersionName(android.sourceSets.main.manifest.srcFile)
    versionCode = manifestParser.getVersionCode(android.sourceSets.main.manifest.srcFile)
}

sourceSets 放在 defaultConfig 前。
