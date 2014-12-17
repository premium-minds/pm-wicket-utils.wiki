# DrawerManager

The DrawerManager is a component that manages stacks of modal drawers that derive from [AbstractDrawer](AbstractDrawer).

**You can see a demo here.**

## How to use

Example using with a table:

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
	};

	protected Panel getDrawer(String id) {
		return new EmptyPanel(id);
	}

	public DrawerManager getDrawerManager() {
		return manager;
	}
}
```
