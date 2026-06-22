
## Issues

Bug Reports, Features Requests, and Asking for help can be done in [Issues](https://github.com/AadarshDevi/FloatDataVisualizer/issues).

### Issue Labels

When creating [Issues](https://github.com/AadarshDevi/FloatDataVisualizer/issues), it is important to understand
the labels associated with the issue. You can find the labels and their descriptions [here](https://github.com/AadarshDevi/FloatDataVisualizer/labels).

Issues: Users come here for these
1. [![bug](https://img.shields.io/badge/label-bug-b60205)](https://github.com/AadarshDevi/FloatDataVisualizer/labels/bug) user finds something abnormal
   - [![critical](https://img.shields.io/badge/label-critical-c41846)](https://github.com/AadarshDevi/FloatDataVisualizer/labels/critical) If the bug found is ground-breaking
2. [![feature](https://img.shields.io/badge/label-feature-5319e7)](https://github.com/AadarshDevi/FloatDataVisualizer/labels/feature) User requests a feature in the app that might be useful
3. [![help](https://img.shields.io/badge/label-help-4bd0c4)](https://github.com/AadarshDevi/FloatDataVisualizer/labels/help) User is asking for help related to the app
> [!NOTE]
> Please check out the [Float Wiki](https://github.com/AadarshDevi/FloatDataVisualizer/wiki) before requesting help.

Process: Something that happens
1. [![dev](https://img.shields.io/badge/label-dev-fbca04)](https://github.com/AadarshDevi/FloatDataVisualizer/labels/dev) the bug / feature is actively being worked on
2. [![completed](https://img.shields.io/badge/label-completed-89eb20)](https://github.com/AadarshDevi/FloatDataVisualizer/labels/completed) bug is fixed / feature is completed
2. [![shipped](https://img.shields.io/badge/label-shipped-410384)](https://github.com/AadarshDevi/FloatDataVisualizer/labels/shipped) bug/feature is in release
3. [![tested](https://img.shields.io/badge/label-tested-006b75)](https://github.com/AadarshDevi/FloatDataVisualizer/labels/tested) bug/feature is being tested
4. [![willdo](https://img.shields.io/badge/label-willdo-1d76db)](https://github.com/AadarshDevi/FloatDataVisualizer/labels/willdo) the feature will be added / bug will be fixed
5. [![wontdo](https://img.shields.io/badge/label-wontdo-ffffff)](https://github.com/AadarshDevi/FloatDataVisualizer/labels/wontdo) the feature will not be added / bug will not be fixed
6. [![limbo](https://img.shields.io/badge/label-limbo-cecd7a)](https://github.com/AadarshDevi/FloatDataVisualizer/labels/limbo) the feature might be added / bug might be fixed
7. [![request](https://img.shields.io/badge/label-request-a3af27)](https://github.com/AadarshDevi/FloatDataVisualizer/labels/request) A feature will be considered to be added to the app.

Dev Labels: Labels useful for the Dev
1. [![proccess](https://img.shields.io/badge/label-proccess-039459)](https://github.com/AadarshDevi/FloatDataVisualizer/labels/proccess) Some internal restructure, code fixing, etc

### Bug Report

1. Go to [Issues](https://github.com/AadarshDevi/FloatDataVisualizer/issues)
2. Click **New Issue**
3. Give the **Title** for the Bug
4. Give the process on how the bug was found out
5. If user is using Console version of App, give the logs in it.
6. For the regular users, find [float.log]() and paste its contents
> [!NOTE]
> The log file does not contain any logs. It is being worked on.
7. Once the title and description is added, add the labels below
   1. [![bug](https://img.shields.io/badge/label-bug-b60205)](https://github.com/AadarshDevi/FloatDataVisualizer/labels/bug)
   2. [![critical](https://img.shields.io/badge/label-critical-c41846)](https://github.com/AadarshDevi/FloatDataVisualizer/labels/critical)
> [!NOTE]
> If the user thinks the bug is ground-breaking, add **_critical_** label

### Feature Request

When using the app, if the user feels like a feature would be helpful addition to the app, they can
create a feature request.

1. Go to [Issues](https://github.com/AadarshDevi/FloatDataVisualizer/issues)
2. Click **New Issue**
3. Give the **Title** for the Feature
4. Explain 
   1. what will the feature will do
   2. How is it helpful to the user
5. Once everything is set, add the below labels
   1. [![feature](https://img.shields.io/badge/label-feature-5319e7)](https://github.com/AadarshDevi/FloatDataVisualizer/labels/feature)
   2. [![request](https://img.shields.io/badge/label-request-a3af27)](https://github.com/AadarshDevi/FloatDataVisualizer/labels/request)

### Asking for Help

Read the Wiki, it might have the answer to your questions. If your question(s) were not answered, create an [Issues](https://github.com/AadarshDevi/FloatDataVisualizer/issues)

1. Go to [Issues](https://github.com/AadarshDevi/FloatDataVisualizer/issues)
2. Click **New Issue**
3. Basic version of the Question in **Title**
4. In the description ask your fully detailed question
5. If any material is needed, please add them so others can have an easier time helping.
6. Add the label: [![help](https://img.shields.io/badge/label-help-4bd0c4)](https://github.com/AadarshDevi/FloatDataVisualizer/labels/help)

## Future Updates

### Update 2.1

> [!NOTE]
> [Issue #44](https://github.com/AadarshDevi/FloatDataVisualizer/issues/44)

Improve the convenience of use the FDV App. User will be able to do below things to their Float Connections:

1. Edit
2. Rename
3. Import
4. Import All
5. Export
6. Export All
7. Open

### Update 2.2

> [!NOTE]
> [Issue #40](https://github.com/AadarshDevi/FloatDataVisualizer/issues/40)

Create logs so devs can use it to debug bugs

1. Generate
2. View
3. Export

### Update 2.3

> [!NOTE]
> [Issue #50](https://github.com/AadarshDevi/FloatDataVisualizer/issues/50)

A User manual that is offline and in the app itself. Users don't have to leave the app.

### Update 2.4

> [!NOTE]
> [Issue #66](https://github.com/AadarshDevi/FloatDataVisualizer/issues/66)

Users can enable or disable auto-scrolling for the below Grapher Tabs

1. Terminal
2. Table

> [!NOTE]
> [Issue #39](https://github.com/AadarshDevi/FloatDataVisualizer/issues/39)

Make the terminal tab show --verbose by setting a flag true.
This feature will change the inner workings of the SerialReader, DataStorage, and Grapher UI Controller classes

1. verbose=true > SerialReader can send all data
2. verbose=true > Terminal Tab will see all the texts
3. DataStorage will become more complex

