### gradle
```gradle
repositories {
  maven {
    name = "Modding Playground"
    url  = "https://raw.githubusercontent.com/moddingplayground/maven/main/"
  }

  // If using frame-config-v0, which you likely are
  // (If anyone knows how to make this transitive, please let me know!)
  // UPDATE: I'm planning on making frame-config somewhat 'optional' as a dependency to fix this
  maven {
    name = "Shedaniel"
    url  = "https://maven.shedaniel.me/"
  }
}

dependencies {
  // Including Frame in the build jar has been known to cause issues, so it is recommended to not
  modImplementation "net.moddingplayground.frame:frame-fabric:${FRAME VERSION}"
}
```

#### copy-paste
```gradle
repositories {
  maven {
    name = "Modding Playground"
    url  = "https://raw.githubusercontent.com/moddingplayground/maven/main/"
  }

  maven {
    name = "Shedaniel"
    url  = "https://maven.shedaniel.me/"
  }
}

dependencies {
  modImplementation "net.moddingplayground.frame:frame-fabric:${FRAME VERSION}"
}
```

#### depending on a module
```gradle
modImplementation "net.moddingplayground.frame:MODULE-NAME:${MODULE VERSION}"
```

### fabric.mod.json
```json5
"depends": {
  // You can depend on a specific version or version range if you'd like
  "frame": "*"
}
```