### gradle
```gradle
repositories {
  maven {
    name = "Modding Playground"
    url  = "https://raw.githubusercontent.com/moddingplayground/maven/main/"
  }

  // (If anyone knows how to make these transitive, please let me know!):

  // For frame-config-v0
  maven {
    name = "Shedaniel"
    url  = "https://maven.shedaniel.me/"
  }

  // For frame-enchantments-v0
  maven {
    name = "Jitpack"
    url  = "https://jitpack.io/"
  }
}

dependencies {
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

  maven {
    name = "Jitpack"
    url  = "https://jitpack.io/"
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