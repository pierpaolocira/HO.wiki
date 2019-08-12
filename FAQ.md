# Common issues in setting the development environment up

## General

1. I cannot perform any Gradle task. Error message is ´Could not get unknown property 'POEDITOR_APIKEY' for object of type de.jansauer.poeditor.POEditorExtension´

In case you don't have a POEditor key, you simply need to remove the related reference.
In ´build.gradle´ comment the line refering to ´POEDITOR_APIKEY´, e.g. ´// apiKey = POEDITOR_APIKEY´

## Mac OS X

1. I can compile HO, but when I try to run it a series of runtime exceptions are thrown, and the UI doesn't work as expected. Exceptions relate to ´Aqua´.

Make sure that the following VM Arguments are set:
```
-Dapple.laf.useScreenMenuBar=true -Dapple.awt.showGroupBox=true
```

## Windows

No FAQs available at the moment.

## Linux

No FAQs available at the moment.