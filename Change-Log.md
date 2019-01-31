## [8.5.1-SNAPSHOT] - TBD

### Bug Fixes

- [#186](https://github.com/gluonhq/scenebuilder/issues/186) - Fix i18n feature
- [#174](https://github.com/gluonhq/scenebuilder/issues/174) - Fix for DialogPane "Button Types" don't support ButtonType.OK
- [#145](https://github.com/gluonhq/scenebuilder/issues/145) [#173](https://github.com/gluonhq/scenebuilder/issues/173) - Fix Menu Bar interaction on Linux for SB 8

### Changes

- [Integration with Java 11](https://github.com/gluonhq/scenebuilder/pull/199)
- [#205](https://github.com/gluonhq/scenebuilder/issues/205) - All SceneBuilder javadoc points to openjfx.io
- [Move SelectionBar css file](https://github.com/gluonhq/scenebuilder/pull/214)
- [Replace wildcard imports with individual class imports](https://github.com/gluonhq/scenebuilder/pull/217)
- [Replace AppBar with BottomNavigation in View template](https://github.com/gluonhq/scenebuilder/pull/212)
- [Store Color as an object instead of its web string representation](https://github.com/gluonhq/scenebuilder/pull/209)

### New Features

- [#172](https://github.com/gluonhq/scenebuilder/issues/172) - Add support for Stage and Scene as FXML file root
- [#171](https://github.com/gluonhq/scenebuilder/issues/171) - Add an option to disable accordion menu animation
 

## 8.5.0 - May 28, 2018

### Bug Fixes

- [#131](https://github.com/gluonhq/scenebuilder/issues/131) - Add required imports when using GlueElements
- [#158](https://github.com/gluonhq/scenebuilder/issues/158) - NullPointerException when including FXML file
- [#159](https://github.com/gluonhq/scenebuilder/issues/159) - NullPointerException when dealing with StringListEditor, FunctionalInterfaceEditor and DurationEditor
- [JDK-8134249](https://bugs.openjdk.java.net/browse/JDK-8134249) - FXML LoadException in OSGi environments
- [#175](https://github.com/gluonhq/scenebuilder/issues/175) - Font editor not added to Inspector for custom controls

### New Features

- [#41](https://github.com/gluonhq/scenebuilder/issues/41/) - Resize lines in content panel
- Edit features for Quad, CubicCurve, Polyline and Polygon shapes
- Support for Gluon Mobile 5.0.0
- Japanese translations added