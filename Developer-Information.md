# **How do I integrate this mod into my project?**

<br>

<span style="font-size:14px;font-family:verdana">Include the maven repository under your "repositories" category, and then add the tooltipoverhaul jar dependency.</span>

```
repositories {
    maven {
        name = "Xylonity's vault"
        url = "https://raw.githubusercontent.com/Xylonity/maven-centralish/main/maven/"
    }
}

dependencies {
    // Forge
    implementation fg.deobf("dev.xylonity.tooltipoverhaul:tooltipoverhaul-forge-${minecraft_version}:${tooltipoverhaul_version}")
    // Fabric
    modImplementation "dev.xylonity.tooltipoverhaul:tooltipoverhaul-fabric-${minecraft_version}:${tooltipoverhaul_version}"
    // Common (in case you're using a multiloader template)
    implementation "dev.xylonity.tooltipoverhaul:tooltipoverhaul-common-${minecraft_version}:${tooltipoverhaul_version}"

    // Forge implementation example
    implementation fg.deobf("dev.xylonity.tooltipoverhaul:tooltipoverhaul-forge-1.20.1:1.5.0")
}
```
