# albox-flutter-plugins

Native Flutter plugins for the Albox SGC DRM embedder. Each plugin is a shared
object loaded from `<app>/plugins/*.so` and registers through the Flutter C ABI
(`<Name>RegisterWithRegistrar(FlutterDesktopPluginRegistrarRef)`).

One directory per plugin; a shared CMake helper builds them. The Yocto recipes
live in `meta-albox/recipes-graphics/albox-flutter-plugins/`.
