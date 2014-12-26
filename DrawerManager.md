# DrawerManager

The DrawerManager is a component that manages stacks of modal drawers that derive from [AbstractDrawer](AbstractDrawer).

**You can see a demo [here](http://pm-wicket-utils-demo.premium-minds.com/drawer).**

## How to use

Using the DrawerManager is as simple as adding it to the page, then invoking its API:

```html
<div wicket:id="drawermgr"></div>
```

```java
public class MyPage extends WebPage {
    private DrawerManager manager;

    public MyPage() {
        manager = new DrawerManager("drawermgr");
        add(manager);
...
        add(new AjaxLink<Void>("link") {
            @Override
            protected void onClick(AjaxRequestTarget target) {
                manager.push(new MyDrawer(), target);
            }
        });
    }
}
```
