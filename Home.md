Welcome to the Cybozu.AppendScheduleDemo wiki!

#List数据源与BindSource对象
在制作Demo过程中，使用了ComboBox,ListBox等对象并采用List<T>作为数据源。
这种方式比较简单：只需要定义一个类，即List<T>中的T。类中根据需要可定义多个属性。
数据绑定时直接将该List对象赋给ListBox等对象的DataSource属性，同时需指定ValueMember和DisplayMember属性。
但是这种方法有个问题：系统不允许直接操作ListBox的Items属性。此时只能同过操作数据源的方法来更新数据。

这时又会出现新的问题：更新数据源后，画面没有变化。。。

为了解决这个问题，在数据源绑定的时候，使用BindSource对象封装List<T>对象。
将BindSource对象赋值给ListBox等对象的DataSource属性。当数据源变更发生后，调用BindSource对象的ResetBinding方法，画面就会跟着刷新。



