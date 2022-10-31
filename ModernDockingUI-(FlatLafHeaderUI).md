The ModernDockingUI package provides an extension to DefaultHeaderUI in ModernDocking that provides svg icons.

In order to use the FlatLafHeaderUI as the header of your panel, override the createHeaderUI method in the Dockable interface and return a new FlatLafHeaderUI.

```java
DockingHeaderUI createHeaderUI(HeaderController headerController, HeaderModel headerModel) {
	return new FlatLafHeaderUI(headerController, headerModel);
}
```