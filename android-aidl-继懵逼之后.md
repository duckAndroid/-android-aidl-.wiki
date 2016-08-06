####   上一篇，我写了一个最简单的`aidl`的实现。[传送门](https://github.com/duckAndroid/-android-aidl-/wiki/android-aidl-%E4%BB%8E%E6%87%B5%E9%80%BC%E5%BC%80%E5%A7%8B)，里面所做的事情就是，通过`aidl`获取一个`int`类型的随机数。
### 这一篇呢，我准备实现一下，如何通过`aidl`传递一个`pojo`对象。
这里，我准备定义一个`Student`对象，作为`pojo`来传递。不过需要说明的：任何可以传递的自定义对象都需要实现`Parcelable`接口，不然传递不了。

> 由于这一篇是基于上一篇来进行的，所以，如果你没有看上一篇而直接看这一篇的话，可能会产生一些生理上的不适。在此，先说声抱歉。然后诚恳地建议您呢，先浏览一下上一篇的内容。

好了，现在来一步步实现了：

1. 如何定义用来传递的`pojo`对象。
2. 定义了`pojo`对象之后，如何通过`aidl`传递。
3. `pojo`对象如何实现双向的传递。
----------------------------------

#### * 如何定义一个`pojo`对象？ 就像这样：

```java
public class Student {
    public long id;
    public String name;
}
```
* 然后，就需要实现`Parcelable`接口了。如何实现？其实我也不知道怎么实现。但是`android studio`里面有自动生成`parcelable`接口的方式。具体操作就不描述了，现在呢，实现了`parcelable`接口的`pojo`对象长这样的：

```java
public class Student implements Parcelable {
    public long id;
    public String name;

    @Override
    public int describeContents() {
        return 0;
    }

    @Override
    public void writeToParcel(Parcel dest, int flags) {
        dest.writeLong(this.id);
        dest.writeString(this.name);
    }

    public Student() {
    }

    protected Student(Parcel in) {
        this.id = in.readLong();
        this.name = in.readString();
    }

    public static final Parcelable.Creator<Student> CREATOR = new Parcelable.Creator<Student>() {
        @Override
        public Student createFromParcel(Parcel source) {
            return new Student(source);
        }

        @Override
        public Student[] newArray(int size) {
            return new Student[size];
        }
    };
}
```
#### * 定义了`pojo`对象之后，如何通过`aidl`传递？
* ok,用于`aidl`的`pojo`对象已经生成了。现在，我们要定义一个`.aidl`文件对应该`pojo`对象。
在'aidl'目录下，创建一个`package`对应之前定义的`Student`类所在的`package`,然后在该包下创建一个`aidl`文件，名为:`Student.aidl`。因为这是一个用于数据传递的`paracelable`，所以里面没有任何的方法和接口。那么定义之后的`Student.aidl`长这样：

```java
// Student.aidl
package com.pythoncat.ipcorservice.bean;

// Declare any non-default types here with import statements
parcelable Student;
```
> 需要说明的，我这里将`Student`放在了一个专门的`bean`包中，所以，我定义的`Student.aidl`也必须是这个包中的，就像第二行那样声明`package`。

* 定义了`pojo`对应的`aidl`对象还不够，接下来就要让`aidl`接口去做传递该对象的事情了。这里，我在上一篇中就已经定义过的`NormalBinder`中，添加一个新的方法`Student getStudent();`。当然别忘了导`Student.aidl`所在的包`import com.pythoncat.ipcorservice.bean.Student;`.于是，现在的`NormalBinder`长这样的：

```java
// NormalBinder.aidl
package com.pythoncat.ipcorservice;
import com.pythoncat.ipcorservice.bean.Student;
// Declare any non-default types here with import statements

interface NormalBinder {
     /**
      * Demonstrates some basic types that you can use as parameters
      * and return values in AIDL.
      */
     void basicTypes(int anInt, long aLong, boolean aBoolean, float aFloat,
             double aDouble, String aString);
     int getResult();

     Student getStudent();
 }
```
* 改变了`NormalBinder`的`aidl`文件之后，`rebuild`一下项目。这时候之前定义的`NormalService$RemoteBinder`会报错，提示有未实现的方法需要实现。这个方法当然就是刚才添加的方法。于是，就实现一下。那么，实现之后的`RemoteBinder`长这样的：

```java
public class RemoteBinder extends NormalBinder.Stub {

        @Override
        public void basicTypes(int anInt, long aLong, boolean aBoolean, float aFloat, double aDouble, String aString) throws RemoteException {

        }

        @Override
        public int getResult() throws RemoteException {
            return new Random().nextInt(500);
        }

        @Override
        public Student getStudent() throws RemoteException {
            Student stu = new Student();
            stu.id = 10086;
            stu.name = "pythonCat";
            return stu;
        }
    }
```
> 看到什么变化没有，就是多了一个`getStudent()`方法。而且，我给里面的对象属性都赋值了。这么做是为了后面验证获取到的`pojo`对象是不是当前定义的对象。

* 现在呢，接口已经定义好了。接下来就是看调用者了。找到之前定义的`NormalActivity`，找到之前已经赋值的`mBinder`对象（`mbinder`也就是`NormalBinder`的具体实现），然后，调用`getStudent()`方法，看看能不能获取到`pojo`。

```java
 Student stu = mBinder.getStudent();
 tvStudent.setText(getString(R.string.tip_student, stu.toString()));
```
依然是借助之前的按钮的点击事件。在点击事件中，完成该`pojo`对象的获取，已经`textview`上的显示。当然，我这样又添加了一个新的`textview`，这个就不必多说明了吧。
ok，现在代码应该是已经完成了，跑起来吧，看看效果。

* **果然，界面上显示出来之前定义的`Student`对象了。(由于markdown上贴图的不方便，我就不贴图了。)**

不过，因为这次获取的对象是固定的，所以现在的效果就是，每一次点击，界面上出现一个500以内的随机数和一个`Student`对象，但是，`Student`对象永远显示`id=10086,name=pythonCat`。不过这个不重要，因为我们已经完成了通过`aidl`传递一个`pojo`对象。

* 相信到这里，大家也明白了如何通过`aidl`传递一个`pojo`对象了吧。
#### 小结：
> 如何通过`aidl`传递一个`pojo`对象


1. 定义一个需要被`aidl`的`pojo`
2. 让该`pojo`实现`parcelable`接口
3. 定义一个相同路径/包名的`.aidl`文件。里面的内容就是`parcelable POJOName;`
4. 进行数据传递的`.aidl`中添加获取该`parcelable`对象的方法，当然，需要导入该`parcelable`对应的包。
5. 被绑定的服务中，映射到`aidl`接口的`Binder`类，实现新添加的方法，返回需要的`pojo`对象
6. 在调用者`activity`中，通过已经获取的`Binder`对象，调用获取`pojo`的方法，获取该`pojo`，完成`pojo`的`aidl`调用。

> 总结的比较啰嗦，但是应该算是全面，没有遗漏，也没有废话。{哈哈哈哈哈}

---------------------------

#### 接下来，我们来实现一下`pojo`的双向传递、因为上面的实现中，仅仅有一个`getStudent()`方法，也就是说，是从服务端传递给客户端。没有从客户端传递数据给服务端。
> 那么，该如何实现双向的传递呢？ 其实我也不知道，但是我猜想，我提供一个 `setStudent()` 方法应该就可以了吧？

* 那么，我就按照这个想法去做吧。
    * 首先，我在`NormalBinder`中添加一个方法，`void addStudent(Student s);` 然后`rebuild`项目。但是，`rebuild`之后，编译出错了。看下`log`：
    
    ```java
     'Student s' can be an out parameter, so you must declare it as in, out or inout.
    ```
    * 看它的意思，是说我要给`void addStudent(Student s);`的参数添加一个修饰符，指定是`in`还是`out`还是`inout`。这都是些什么鬼啊？不管它，我直接给一个`inout`应该就平安了吧。于是，修改之后的`Normalbinder`长这样：
    ```java
    // NormalBinder.aidl
    package com.pythoncat.ipcorservice;
    import com.pythoncat.ipcorservice.bean.Student;
    // Declare any non-default types here with import statements
    
    interface NormalBinder {
         /**
          * Demonstrates some basic types that you can use as parameters
          * and return values in AIDL.
          */
         void basicTypes(int anInt, long aLong, boolean aBoolean, float aFloat,
                 double aDouble, String aString);
         int getResult();
    
         Student getStudent();
    
         void addStudent(inout Student s);
     }
     ```
    * 修改之后，我继续`rebuid`项目，依然给我编译失败。说什么我需要在`Student`中添加`readFromParcel()`方法。于是百度了一下，添加了该方法。添加之后的`Student`长这样：
    ```java
    public class Student implements Parcelable {

    public long id;
    public String name;

    @Override
    public int describeContents() {
        return 0;
    }

    @Override
    public void writeToParcel(Parcel dest, int flags) {
        dest.writeLong(this.id);
        dest.writeString(this.name);
    }

    public void readFromParcel(Parcel in) {
        this.id = in.readLong();          // 先读出 id，保持与写同顺序
        this.name = in.readString();  // 其次读出 name，保持与写同顺序
    }

    public Student() {
    }

    protected Student(Parcel in) {
        this.id = in.readLong();
        this.name = in.readString();
    }

    public static final Creator<Student> CREATOR = new Creator<Student>() {
        @Override
        public Student createFromParcel(Parcel source) {
            return new Student(source);
        }

        @Override
        public Student[] newArray(int size) {
            return new Student[size];
        }
    };

    @Override
    public String toString() {
        return "Student{" +
                "id=" + id +
                ", name='" + name + '\'' +
                '}';
    }
}
```
    * ok，再次`rebuild`项目。这次成功了。不过提示我`RemoteBinder`又报错了。当然会报错了，因为接口中又添加新方法了，当然需要实现新方法了。于是，实现之后的`RemoteBinder`长这样：
    ```java
    public class RemoteBinder extends NormalBinder.Stub {

        private Student stu;

        @Override
        public void basicTypes(int anInt, long aLong, boolean aBoolean, float aFloat, double aDouble, String aString) throws RemoteException {

        }

        @Override
        public int getResult() throws RemoteException {
            return new Random().nextInt(500);
        }

        @Override
        public Student getStudent() throws RemoteException {
            if (this.stu != null) {
                this.stu.name = this.stu.name+" hello pythonCat!";
                return this.stu;
            } else {
                Student stu = new Student();
                stu.id = 10086;
                stu.name = "pythonCat";
                return stu;
            }
        }

        @Override
        public void addStudent(Student s) throws RemoteException {
            this.stu = s;
        }
    }
    ```
    * 现在一切看起来正常，我们就去让调用者来调用该方法，看能不能实现客户端到服务端的`pojo`的跨进程传递。
    > 在`NormalActivity`中，找到`mbinder`，调用`addStudent(s);`方法
    ```java
        Student s = new Student();
        s.name=this.toString();
        s.id=Thread.currentThread().getId();
        mBinder.addStudent(s);
    ```
    * 那么，现在。就跑起来吧。`run app`一下。没有抛异常。点击按钮，果然将刚才定义的`Student`对象传递到`Binder`中了。因为现在`textview`中显示的是`id=1,name="com.xxx.xxx hello pythonCat!`。
    说明当前调用的是主线程。而且将当前类对象的`toString()`传递过去了，并且在'RemoteBinder'中，将'name'再次赋值为'+hello pythonCat'传递过来了！
    
** 现在，算是完成了`aidl`中`pojo`的双向传递。** 不过是在单'module'中完成的。
### 结语
* 相信通过这篇的说明，大家对`aidl`的实现会有一个进一步的了解了吧。当然，通过这个记录，我也会对如何通过`aidl`实现`pojo`类型的数据传递更熟练了一点。
* 如何通过`aidl`实现多`module`之间的数据传递，如何实现不同`app`直接的数据传递等等，这些问题可能会在接下来的篇幅中一一说明。也许不会。
* 这篇是完全衔接于上一篇的，里面提到的一些类都是在上一篇中定义的。当然，如果你实在不耐烦连篇累牍地絮絮叨叨。那么就直接看代码好了。[传送门](https://github.com/duckAndroid/-android-aidl-/tree/master)
* 其中 `tag v1.0`是[**上一篇**](https://github.com/duckAndroid/-android-aidl-/wiki/android-aidl-%E4%BB%8E%E6%87%B5%E9%80%BC%E5%BC%80%E5%A7%8B)的实现，`tag v1.1`是本篇的实现。