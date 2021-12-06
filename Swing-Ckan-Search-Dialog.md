---
About Ckan see [homepage](http://ckan.org/), [documentation](http://docs.ckan.org/en/latest/) and [github](https://github.com/ckan/ckan)

## maven
```
<dependency>
  <groupId>net.anwiba.spatial</groupId>
  <artifactId>anwiba-spatial-swing-data-ckan</artifactId>
  <version>1.1.158</version>
</dependency>
```
### Swing Ckan Search Component

![show view](https://github.com/AndreasWBartels/libraries/wiki/images/dialog-ckan-search.png)

## usage

---
    final IDialogLauncher launcher = new CkanSearchDialogLauncherFactory(
        CkanConnectionManagerPopupActionFactory.this.dialogsContainer,
        CkanConnectionManagerPopupActionFactory.this.requestExecutorBuilderFactory,
        dataSetResultsConsumer,
        dataSetConsumer,
        resourceOpenConsumer,
        disposeBlock,
        zoomToConsumer,
        datasetIdentifierDistributor,
        packageQueryConditionModel,
        envelopeDistributer,
        new FormatsNameConverter()).create(
            parentComponent,
            CkanConnectionManagerPopupActionFactory.this.preferences,
            connection);
    if (launcher == null) {
      new MessageDialogLauncher().info().title(Messages.ckan_search).text(Messages.empty_result).launch(
          parentComponent);
      return;
    }
    launcher.launch(parentComponent);

---
