The Dockable interface is the main interface that an application will use to interact with Modern Docking.

Panels in the application should implement the Dockable interface and provide implementations for all the methods. Modern Docking will then use all of these values to perform many of the actions in the framework.

| Method | Description |
| ------ | ----------- |
| persistentID | |
| type | |
| tabText | |
| tabIcon | |
| floatingAllowed | |
| limitToRoot | |
| style | |
| allowClose | |
| allowPinning | |
| allowMinMax | |
| hasMoreOptions | |
| addMoreOptions (optional) | |
| createHeaderUI (optional) | |