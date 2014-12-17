# AbstractDrawer

AbstractDrawer is the base class from which drawers used with [DrawerManager](DrawerManager) must derive. 

## How to use

DrawerManager is an abstract class and is not meant to be used directly. Instead, each actual drawer class must derive from it and extend it, in the same manner as any other component that derives from a wicket Panel. At the very least, derived classes should override onInitialize() to create and initialize their content.

Projects may also implement their own intermediate abstract classes if they want common functionality in all drawers across the application, as shown in the following example:

```html

<wicket:panel>
    <div class="modal-dialog modalCustom-dialog">
        <div class="modalCustom-content modal-content modal-scroll/">
            <button class="btn-flat back inline-input form-padding spinner" data-dismiss="modal-drawer" aria-hidden="true">
                <i class="fa fa-long-arrow-left"></i>
                <span><wicket:container wicket:id="back">back</wicket:container></span>
            </button>
            <div class="row-fluid head">
                <legend>
                    <wicket:container wicket:id="title"> </wicket:container>
                </legend>
                <div class="separator-line"></div>
                <h5>
                    <wicket:container wicket:id="subtitle"></wicket:container>
                </h5>
                <div class="modal-top-right-button">
                    <div class="inline">
                        <button class="btn-flat submit" wicket:id="submit">
                            <wicket:message key="submit" />
                        </button>
                    </div>
                    <div class="inline">
                        <button class="btn-flat back" data-dismiss="modal-drawer" aria-hidden="true">
                            <wicket:container wicket:id="back">back</wicket:container>
                        </button>
                    </div>
                </div>
            </div>
            <div wicket:id="content"></div>
        </div>
    </div>
</wicket:panel>

```

```java

public abstract class Drawer extends AbstractDrawer {
	private static final long serialVersionUID = 1L;
	public static final String CONTENT_ID = "content";
	public static final String SMALL_SIZE_CSS = "small-stack";
	
	@Override
	protected void onInitialize() {
		super.onInitialize();
		add(new Label("title", getTitle()));
		add(new Label("subtitle", getSubtitle()));
		add(getSubmitComponent("submit")); 
		
		add(new Label("back", getClose()));
		add(getContent(CONTENT_ID));
	} 

	
	public String getTitle(){
		return getString("title", getDefaultModel(), "");
	}

	/*
	 * Override me to add a submit 
	 */
	public Component getSubmitComponent(String string) {
		return new EmptyPanel(string).setVisible(false);
	}
	
	public abstract Panel getContent(String id);
	
	private String getClose() {
		return getString("back", getDefaultModel(), "BACK");
	}

	private String getSubtitle() {
		return getString("subtitle", getDefaultModel(), "");
	}
}

```