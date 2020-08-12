Requires [IntelliJ](https://www.jetbrains.com/idea/) and the [Plugin DevKit plugin](https://jetbrains.org/intellij/sdk/docs/basics/getting_started/using_dev_kit.html).

## Build for release
1. Build → Build Project.
2. Build → Prepare Plugin Module blackbird-jetbrains for deployment.
3. Check the generated `blackbird-jetbrains.jar` by installing the plugin manually.
4. Upload the `blackbird-jetbrains.jar` to https://plugins.jetbrains.com/.

## Troubleshooting

### Built jar is 1kB (should be >5kB) or no `out` folder appears when doing Build → Build Project

1. Go to File → Project Structure → Project.
2. “Project compiler output” should be `/path/to/blackbird-jetbrains/out`
3. Go to File → Project Structure → Modules.
4. “Sources” tab should list the content root and have the `resources` folder marked as a resource.
5. “Dependencies” should have a “Module SDK” set to the current SDK version, as in the [final plugin setup steps](https://jetbrains.org/intellij/sdk/docs/basics/getting_started/creating_plugin_project.html).

If the built jar is still 1kb, try [recreating the theme project](https://jetbrains.org/intellij/sdk/docs/reference_guide/ui_themes/themes.html) and copying existing files across. Be sure that the `themeProvider` ID is the same as the original in `resources/META-INF/plugin.xml`.