# DrawerManager

The DrawerManager is a component that manages stacks of modal drawers that derive from [AbstractDrawer](AbstractDrawer).

**You can see a demo here.**

## How to use

Using the DrawerManager is as simple as adding it to the page, then invoking its API:

```html
<div wicket:id="drawerbaseid"></div>
```

```java
public class MyPage extends WebPage implements IAjaxIndicatorAware {
    public static final String DRAWER_BASE_ID = "drawerbaseid";

    private DrawerManager manager;

    public MyPage() {
        manager = new DrawerManager(DRAWER_BASE_ID);
    }

    @Override protected void onInitialize() {
        add(manager);
        Label myLabel = new Label("Open Drawer");
        myLabel.add(new AjaxEventBehavior("onclick") {
            private static final long serialVersionUID = 1L;
            @Override
            protected void onEvent(AjaxRequestTarget target) {
                final int id = item.getModelObject().getUserId();
                manager().push(new MyDrawer(), target);
            }
        });
    }
}
```
