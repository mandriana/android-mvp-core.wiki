Here you will find a way to deal with specific cases.

# I need a context in my presenter

Despite the fact you should avoid it, your presenter may need an access to a context. The easiest way to do it, is using dependency injection in your presenter class.

If you do no want to hold a context reference in your presenter, you can do it this way :

1. Create a view interface to access the context :

```java
public interface ContextView {
    Context getCurrentContext();
}
```

2. Make your custom view interface extends the ContextView : 

```java
public interface MainView extends ContextView {
    void onTaskCompleted();
}
```

3. Implement the view :

```java
public class MainActivity extends BasePresenterActivity<MainPresenter> 
    implements MainView {

    @NonNull
    @Override
    protected MainPresenter instantiatePresenter() {
        return new MainPresenter();
    }

    @Override
    public Context getCurrentContext(){
        return this;
    }

    // ... Make a call to getPresenter().doTask()
}
```