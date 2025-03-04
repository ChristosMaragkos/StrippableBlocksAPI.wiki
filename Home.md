# Welcome to the StrippableBlocksAPI wiki!

**StrippableBlocksAPI** is a lightweight library for Fabric written for Minecraft 1.21, 1.21.1, and 1.21.4.

## What is StrippableBlocksAPI?
StrippableBlocksAPI allows modders to easily register blocks with stripped variants, without needing to define an axis property, which is required by the Fabric API’s StrippableBlocksRegistry. By using this API, you can add stripped variants for any block, seamlessly integrating them into your mod while keeping your code clean and simple.

This library was created to make adding stripped block variants more convenient for modders, eliminating the need to worry about unnecessary properties like the axis when registering blocks.

## Key Features

- **No Axis Property Required**: Stripped variants can be registered without needing an axis property, unlike the Fabric API's StrippableBlocksRegistry.
- **Simple API Integration**: Easily integrates into your existing mod with minimal configuration required.
- **Minecraft Version Compatibility**: Works for Minecraft 1.21, 1.21.1, and 1.21.4.
- **Lightweight & Efficient**: Designed to be easy on performance and maintainable for modders who need stripped variants for their blocks.

## How It Works
StrippableBlocksAPI simplifies the process of registering blocks with stripped variants. Instead of requiring blocks with stripped variants to have axis properties, you can use the provided utilities to register your blocks and their stripped versions in one clean and simple step. The API also works by modifying the behavior of `AxeItem` via mixin, streamlining the registration process even further.