*(An example of implementing a custom sign type can be found in the [Frame woods testmod](https://github.com/moddingplayground/frame-fabric/blob/1.19/frame-woods-v0/src/testmod/java/net/moddingplayground/frame/test/woods/FrameWoodsTest.java#L23-L31))*

### prerequisites
- `frame-woods-v0` for `FrameSignType`
  - depends on `frame-rendering-v0`
- `frame-content-registries-v0` for `StateRegistry`

### psuedocode
```java
// Register a sign type.
SignType TYPE = FrameSignType.register(new Identifier(...));

// Register sign blocks.
Block SIGN = Registry.register(..., new SignBlock(..., TYPE));
Block WALL_SIGN = Registry.register(..., new WallSignBlock(..., TYPE));

// Add registered sign blocks to the sign block entity's supports list.
// Failing to do this means that the sign UI will not work, and signs will not render.
StateRegistry.BLOCK_ENTITY_SUPPORTS.apply(BlockEntityType.SIGN).add(SIGN, WALL_SIGN);
```

### assets
- `(namespace)/textures/entity/signs/(path).png`