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
    void onTaskFailed();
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

4. Access the context in the presenter

```java
public class MainPresenter extends RxPresenter<MainView> {

    public static final String TASK = "myTask";

    public void doTask(){
        MainView view = getView();

        if(view != null){

            // You can access the context
            String s = view.getCurrentContext().getResources().getString(R.string.sample);

            start(TASK, Observable.just(s), 
                null,
                new OnError<MainView>() {
                    @Override
                    public void call(@NonNull MainView mainView, @NonNull Throwable throwable) {
                        mainView.onTaskFailed();
                    }
                },
                new OnCompleted<MainView>() {
                    @Override
                    public void call(@NonNull MainView mainView) {
                        mainView.onTaskCompleted();
                    }
                });
        }
    }
}
```

