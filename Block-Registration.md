# Block Registration

This page explains how to register blocks with stripped variants using the **StrippableBlocksAPI** and provides an understanding of why this API was created and how it works.

## What is the StrippableBlocksAPI?

The **StrippableBlocksAPI** was designed to let modders define blocks with stripped variants that **do not have an axis property**. This means you can easily register stripped variants for simple wooden blocks (like [Pedestals](https://www.curseforge.com/minecraft/mc-mods/pedestals-display-your-items)) without needing to manually manage axis properties. By using this API, you can focus on your blocks without worrying about giving them an `axis` property (as required by the `StrippableBlockRegistry` that the Fabric API uses.

### Why Use StrippableBlocksAPI?

In Minecraft, blocks like logs typically require an **axis property** to differentiate their stripped variants. However, not all blocks that should have stripped variants require this property, and handling it manually can be cumbersome. The **StrippableBlocksAPI** simplifies the process by letting you define blocks with stripped variants **without needing the axis property**. This is especially useful for simple wooden blocks that have no additional properties.

---

## Registering Stripped Block Variants

### Step 1: Register Stripped Variants

You can register your blocks and their stripped variants using the **StrippableCustomRegistry** class.

```java
StrippableCustomRegistry.register(YourBlock, YourStrippedBlock);
```

Add this registration code during your mod’s initialization process, such as inside the `onInitialize()` method. This process maps a regular block (e.g., a log) to its stripped version, and the API will handle the rest.

This tells the API that when **`YourBlock`** is stripped, it should be replaced with **`YourStrippedBlock`**. You don’t need to worry about either block needing axis properties in this registration process.

### Step 2: Retrieving Stripped Variants

Once your blocks are registered, you can retrieve the stripped variant of any registered block using the `getStrippedResult()` method in case you need it elsewhere in your mod.

```java
Block strippedBlock = StrippableCustomRegistry.getStrippedResult(Blocks.YourBlock); //Will return YourStrippedBlock
```

This allows you to programmatically interact with the stripped version of any registered block.

---

## How the API Works

### No Axis Property Needed

The API works by interacting with **AxeItem** through a **Mixin**, so that blocks registered via `StrippableCustomRegistry` are treated the same way as vanilla strippable blocks.

---

## Conclusion

The **StrippableBlocksAPI** makes it easier for modders to register stripped variants for blocks without having to deal with the axis property. This is particularly useful for simple wooden blocks that don't need axis differentiation, allowing you to register and interact with stripped variants more efficiently.