## 一、MVC (Model View Controller)

MVC是 Model-View-Controller
的简称。简单来说MVC是用户操作View，View调用Controller去操作Model层，然后Model层将数据返回给View层展示。

- 模型层(Model) 负责与数据库和网络层通信，并获取和存储应用的数据；
- 视图层(View) 负责将 Model 层的数据做可视化的处理，同时处理与用户的交互；
- 控制层(Controller) 用于建立Model层与View层的联系，负责处理主要的业务逻辑，并根据用户操作更新 Model 层数据。

MVC 的结构图如下图所示。

![image](https://github.com/user-attachments/assets/22879670-d908-4111-b329-13cf155eff69)

在 Android 项目的 MVC 架构中由于 Activity 同时充当了 View 层与 Controller 层两个角色，所以 Android 中的 MVC 更像下面的这种结构：

![image](https://github.com/user-attachments/assets/ae0fe865-7d02-4e52-a0b4-e43f41953ba3)

代码示例：

```java
public class MainActivity extends AppCompactActivity implements LoginListener {

    private LoginModel loginModel;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        model = new LoginModel();
        findViewbyId(R.id.btn_fetch_data).setOnClickListener(view -> {
                    String username = findViewById(R.id.et_username).getText().toString();
                    String password = findViewById(R.id.et_password).getText().toString();
                    loginModel.login(username, password, this);
                }
        );
    }

    @Override
    public void onSuccess(User data) {
        // Update UI
    }

    @Override
    public void onFailed(String msg) {
        // Update UI
    }
}
```

###  MVC的缺点

- Android中 Activity/Fragment 承担了View 和Controller两个角色，导致Activity/Fragment中代码庞大；

- View 层与 Model 层存在依赖关系，Model层直接操作View，View的修改会导致Controller和Model都需要改动；

- 开发时不注重分层，Model层代码也被塞进了Activity/Fragment，使得代码层次更加混乱。

## 二、MVP (Model View Presenter)

在 MVC 的基础上进行优化解决。即从 Activity 中剥离出控制层的逻辑，并阻断 Model 层与 View 层的耦合，Model 层不直接与 View 通信，而是在数据改变时让
Model 通知控制控制层，控制层再通知 View 层去做界面更新，这就是 MVP 的架构思想。

MVP 是 Model-View-Presenter 的简称。 简单来说 MVP 就是将 MVC 的 Controller 改为 Presenter，即把逻辑层的代码从 Activity 中抽离到了 Presenter 中，这样代码层次变得更加清晰，其次 Model 层不再持有 View 层，代码更加解耦。

MVP 架构里，将逻辑，数据，界面的处理划分为三个部分，模型(Model)-视图(View)-控制器(Presenter)。各个部分的功能如下：

- 模型层(Model) 与 MVC 中的一致，同样是负责与数据库和网络层通信，并获取和存储应用的数据，区别在于Model层不再与View层直接通信，而是与Presenter层通信。
- 视图层(View) 负责将 Model 层的数据做可视化的处理，同时与Presenter层交互。跟MVC相比，MVP的View层与Model层不再耦合。
- 控制层(Presenter) 主要负责处理业务逻辑，并监听Model层数据改变，然后调用View层刷新UI。

MVP 的结构图如下图所示。

![image](https://github.com/user-attachments/assets/47562464-fb41-4770-af02-eb9673ae0bd8)

View 直接与 Presenter 层通信，当 View 层接收到用户操作后会调用 Presenter 层去处理业务逻辑。接着 Presenter 层通过 Model 去获取数据，Model 层获取到数据后又将最新的数据传回 Presenter。由于Presenter 层又持有 View 层的引用，进而将数据传给View层进行展示。

MVP 和 MVC 最大的不同就是 View 层和 Model 层不互相持有，都通过 Presenter 交互。View 产生事件通知 Presenter，Presenter 中进行逻辑处理后通知 Model 更新数据，Model 更新数据后通知数据给 Presenter，Presenter 再通知 View 更新界面。

代码示例：
```java
public class MainActivity extends AppCompatActivity implements ILoginView {

    private LoginPresenter presenter;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        presenter = new LoginPresenter(this);
        findViewById(R.id.button).setOnClickListener(v -> {
            String username = findViewById(R.id.et_username).getText().toString();
            String password = findViewById(R.id.et_password).getText().toString();
            presenter.login(username, password);
        });
    }

    @Override
    public void loginSuccess(User user) {
        // Update UI.
    }

    @Override
    public void loginFailer(String msg) {
        // Update UI.
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        presenter.onDestroy();
    }

    @Override
    public void showLoading() {

    }

    @Override
    public void dismissLoading() {
    }
}
```

```
public class LoginPresenter {

    // Model 层 
    private LoginModel model;

    // View 层 
    private ILoginView view;

    public LoginPresenter(LoginView view) {
        this.model = new LoginModel();
        this.view = view;
    }

    public void login(String username, String password) {
        view.showLoading();
        model.login(username, password, new LoginListener() {
            @Override
            public void onSuccess(User user) {
                view.loginSuccess(user);
                view.dismissLoading();
            }

            @Override
            public void onFailed(String msg) {
                view.loginFailer(msg);
                view.dismissLoading();
            }
        });
    }

    @Override
    public void onDestory() {
        // recycle instance.
    }
}
```



### 1. MVP 的优点

- 结构清晰，职责划分明确
- 模块间充分解耦
- 有利于组件的重用

### 2. MVP 的缺点

- 引入大量的 IView、IPresenter接口实现类，增加项目的复杂度。
- View 层与 Presenter 相互持有，存在耦合。

## 三、MVVM (Model View ViewModel)

MMVP 相比于 MVC 无疑有很多优点，但其自身也并非无懈可击，再加之 MVP 也并非 Google 官方推荐的架构，因此也只能算得上程序员对于 Android 项目架构优化的野路子。从 2015 年开始，Google 官方开始对 Android 项目架构做出指导，随后推出 DataBinding 组件以及后边一系列的 Jetpack 组件来帮助开发者优化项目架构。Google 官方给出的这一套指导架构就是 MVVM。MVVM 是 **Model-View-ViewModel** 的简称。这一架构在一定程度上解决了 MVP 架构中存在的问题。虽然近期官方的指导架构由 MVVM 变为了 MVI，但 MVVM 依然是目前Android项目的主流架构。

模型层(Model) 与 MVP 中的 Model 层一致，负责与数据库和网络层通信，获取并存储数据。与 MVP 的区别在于 Model 层不再通过回调通知业务逻辑层数据改变，而是通过观察者模式实现。
视图(View) 负责将 Model 层的数据做可视化的处理，同时与 ViewModel 层交互。
视图模型(ViewModel) 主要负责业务逻辑的处理，同时与 Model 层 和 View 层交互。与 MVP 的 Presenter 相比，ViewModel不再依赖View，使得解耦更加彻底。

MVVM 架构的结构图如下:

![image](https://github.com/user-attachments/assets/1267c5be-a4e7-4da5-a1cc-5e89253db150)

MVVM 架构的本质是数据驱动，它的最大的特点是单向依赖。MVVM 架构通过观察者模式让 ViewModel 与 View 解耦，实现了 View 依赖 ViewModel，ViewModel 依赖 Model 的单向依赖。

[MAndroid 架构思想与 MVVM 框架封装](https://juejin.cn/post/7147215414538272776)


